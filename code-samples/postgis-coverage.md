# Delivery coverage in one query

"Do we deliver to this pin?" — point-in-polygon against the branch's active
zones, cheapest fee wins, in a single spatial query.

```sql
SELECT z.id, z.name_en, z.name_ar,
       z."feeAmount", z."etaMinMin", z."etaMinMax"
FROM "DeliveryZone" z
INNER JOIN "BranchDeliveryZone" bz ON bz."zoneId" = z.id
WHERE bz."branchId" = $1
  AND bz."isActive" AND z."isActive" AND z."deletedAt" IS NULL
  AND ST_Contains(z.geom, ST_SetSRID(ST_MakePoint($2, $3), 4326))
ORDER BY z."feeAmount" ASC
LIMIT 1;
```

A miss doesn't end the story — a second query finds whether the pin falls
in *another* branch's active zone, so the UI can say "not deliverable from
here — but branch X covers this address" instead of a bare no:

```sql
SELECT b.id AS "branchId", b.name_en, b.name_ar
FROM "DeliveryZone" z
INNER JOIN "BranchDeliveryZone" bz ON bz."zoneId" = z.id
INNER JOIN "Branch" b ON b.id = bz."branchId"
WHERE bz."branchId" <> $1
  AND bz."isActive" AND z."isActive" AND z."deletedAt" IS NULL
  AND b."isActive" AND b."isAcceptingOrders"
  AND ST_Contains(z.geom, ST_SetSRID(ST_MakePoint($2, $3), 4326))
ORDER BY z."feeAmount" ASC;
```

**Why it matters:** the geometry column carries a spatial index, so the
check is an index probe — and it runs on every checkout and every placement.
The winning zone's name, fee, and ETA freeze onto the order at placement.
The fee is never invented client-side.

*Proven by:* `test/delivery/delivery-coverage.e2e-spec.ts` — including the
overlap ("lowest fee wins"), wrong-branch naming, and axis-order cases.

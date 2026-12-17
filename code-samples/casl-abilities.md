# Permission keys → enforced rules

The translator between "what you hold" and "what the guard enforces". One
permission key fans out to concrete rules; branch-scoped keys become
`$in` conditions, so a rule literally carries its branch ids.

```ts
export function effectiveToCaslRules(effective: EffectiveAccess): CaslRuleData[] {
  // The built-in role compiles to a single rule.
  if (effective.grantsAll) return [{ action: "manage", subject: "all" }];

  const rules: CaslRuleData[] = [];
  const push = (action: string, subject: string, conditions?: Record<string, unknown>) => {
    if (!rules.some(r => r.action === action && r.subject === subject
        && JSON.stringify(r.conditions) === JSON.stringify(conditions ?? null))) {
      rules.push(conditions ? { action, subject, conditions } : { action, subject });
    }
  };

  // Branchless keys → attempt-level rules, no conditions.
  for (const key of effective.permissions.branchless) {
    for (const [action, subject] of PERMISSION_CATALOG[key]?.casl ?? []) push(action, subject);
  }

  // Branch keys → group branch ids per key so each tuple emits one $in rule.
  const keyBranches = new Map<string, Set<string>>();
  for (const [branchId, keys] of Object.entries(effective.permissions.branches))
    for (const key of keys)
      keyBranches.set(key, (keyBranches.get(key) ?? new Set()).add(branchId));

  for (const [key, branchIds] of keyBranches) {
    const field = getBranchField(key);
    const ids = [...branchIds];
    for (const [action, subject] of PERMISSION_CATALOG[key]?.casl ?? [])
      push(action, subject, { [field]: { $in: ids } });
  }

  return rules;
}
```

**Why it matters:** holding `orders.update` on two branches produces one
rule that reads `branchId in [A, B]` — scoping is data, not an `if` in the
service. Revoking an assignment changes the input on the next request, and
the rules rebuild from live rows: no stale claims inside tokens.

*Proven by:* `test/authz/access-admin.e2e-spec.ts` (revocation applies on
the next request) + the manager-assignment matrix suites in
`test/menu.e2e-spec.ts`.

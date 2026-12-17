# Single-flight refresh

One refresh function per app; concurrent callers holding the same refresh
token share one backend request instead of racing rotation.

```ts
export type RotationOutcome =
  | { status: "ok"; accessToken: string; refreshToken: string }
  /** Backend rejected the refresh token: logged out, or reuse after grace. */
  | { status: "unauthorized" }
  /** Network error, 5xx, malformed body. Transient: keep the cookies. */
  | { status: "unavailable" };

const MAX_INFLIGHT = 50;
const inflight: Map<string, Promise<RotationOutcome>> =
  (globalThis as any).__rotations ??= new Map();

export function rotateSession(refreshToken: string): Promise<RotationOutcome> {
  const existing = inflight.get(refreshToken);
  if (existing) return existing;

  const task = requestRotation(refreshToken).finally(() => {
    if (inflight.get(refreshToken) === task) inflight.delete(refreshToken);
  });
  if (inflight.size >= MAX_INFLIGHT) inflight.clear(); // leak guard
  inflight.set(refreshToken, task);
  return task;
}

async function requestRotation(refreshToken: string): Promise<RotationOutcome> {
  let res: Response;
  try {
    res = await fetch(`${AUTH_BASE_URL}/refresh`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      cache: "no-store",
      body: JSON.stringify({ refreshToken }),
    });
  } catch {
    return { status: "unavailable" };
  }
  if (res.status === 401) return { status: "unauthorized" };
  if (!res.ok) return { status: "unavailable" };

  const pair = (await res.json().catch(() => null))?.data;
  if (!pair?.accessToken || !pair?.refreshToken) return { status: "unavailable" };
  return { status: "ok", accessToken: pair.accessToken, refreshToken: pair.refreshToken };
}
```

**Why it matters:** a page render that fires five parallel API calls
produces five 401s — without this, five rotations race and the backend
revokes the family as reuse. The map dedupes them to one call; races that
slip through the process boundary are covered by the backend's grace
window. The three-way outcome (`ok` / `unauthorized` / `unavailable`) is the
policy: only a real rejection ever clears the session.

*Proven by:* `test/auth.e2e-spec.ts` rotation suites (rotation, grace
sibling, single-flight, family revoke).

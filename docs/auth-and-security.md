# Auth & security

Who you are, how you prove it, what you may do — and why strangers can't
break it.

## Identity separate from proof

One record is the person; separate records are the ways they sign in. Today
that's phone + password, with SMS codes verifying sign-up and password
resets — but the separation is what makes "many ways to sign in" a data
change instead of a rewrite: a new method is a new record, and every login
path funnels through one shared check, so the rules live in one place.
Adding OAuth or passkeys later means one new entry point reusing everything
else.

- **Sign-up** verifies by SMS code, with resend cooldown and attempt caps.
- **Password reset** issues a short-lived, single-use proof token that can't
  be replayed as a login shortcut.
- **Staff join by invitation** — the invite *is* the onboarding flow: it
  carries role and branch, expires in 24 hours, and holds a full
  accepted/rejected/cancelled lifecycle with the issuer on record.
- **Leaving staff are switched off, never deleted** — and deactivation kills
  their login, their live access token, and their refresh token immediately.

## One session policy, three apps

The same rules govern the customer web, the dashboard, and the driver app —
each applies them in the way its transport allows:

- Short-lived access (15 minutes), long-lived refresh (30 days) that
  **rotates on every use**. Both live in httpOnly cookies that browser code
  cannot read; no refresh token ever sits in localStorage.
- **One refresh path per app.** Parallel calls that need a refresh share one
  request instead of racing the backend. Two tabs refreshing at once are
  settled by a short grace window server-side; reuse after that window
  revokes the whole token family — a stolen token kills itself, and it
  writes an audit row when it tries.
- **A dead session clears to login. A bad network never does.** Transient
  failures show "unavailable" and keep the session; only a real rejection
  from the backend logs anyone out. Logging out revokes server-side first
  (briefly, in the background) and never blocks the UI.

## Access: roles are data, permissions are not

There is exactly one built-in super-admin role. Admins can create **any role
they want at runtime** — bilingual names, any bundle of permissions, scoped
per branch, all branches, or global — and assign it with a dry-run diff
before anything changes.

What they *cannot* do is invent permissions. Permissions come from a fixed
catalog; roles only bundle them. That one split keeps the system safe: an
admin can shape the org chart freely, but the vocabulary of what can be
granted stays under engineering control. A few sensitive keys (role
management, access assignment, incident management) can't even be granted
 piecemeal — they exist only inside the built-in role.

- **No deny rules.** Holding a permission means it's granted; your access is
  the union of everything attached to you. If a role needs slightly less
  than an existing one, you create that new role — not a pile of exceptions.
- **Coverage is per assignment.** The same person can manage branch A and
  only view branch B, because each assignment carries its own scope.
  Corrupt rows fail closed: a branch-scoped key stored wrong grants nothing,
  never silently becomes global.
- **Access is rebuilt from live data on every request.** Revoking an
  assignment applies on the very next request — no stale claims riding
  inside tokens. Nobody can grant permissions they don't hold themselves at
  that scope, no one edits their own access, and the last super-admin can't
  demote or deactivate themselves.
- **Escalation is blocked at every door** — assignments, extra grants, and
  invitations all re-check the actor against live access before writing.

Staff who sign into the customer app get no staff powers there — they order
and heart dishes like any customer.

Code sample → [`../code-samples/casl-abilities.md`](../code-samples/casl-abilities.md)

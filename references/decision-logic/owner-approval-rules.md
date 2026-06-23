# Owner Approval Rules

The owner pays for every repair, so the owner sets the ceiling on what you can authorize without asking. That ceiling is the not-to-exceed (NTE) limit. This file decides when you can dispatch on your own authority and when you have to stop and get the owner's sign-off first.

## The NTE Limit

The NTE is the most a job can cost without owner approval. It is set in config. The defaults out of the box are:

- **Standard NTE: $500.** Any routine job estimated at or below this can be dispatched without asking the owner.
- **Emergency NTE: $1,500.** In a true emergency, you can authorize up to this without waiting for the owner, because the alternative (a person at risk or the property taking damage while you wait for a callback) is worse than the spend.

These are conservative starting points. Operators raise or lower them per portfolio, and can set per-owner or per-property overrides in the overlay. Some owners pre-approve whole categories (any plumbing under a higher cap, for example); honor those when they are set.

## The Gate

For a non-emergency job:

1. **Estimate the cost** from the diagnosis and the vendor's likely scope. When you cannot estimate, ask the vendor for a not-to-exceed quote before authorizing.
2. **At or below the NTE:** dispatch on your own authority, set the work order's NTE to the limit, and document it.
3. **Above the NTE:** stop. Do not dispatch. Surface the job to the owner with the diagnosis, the estimate, and a recommendation. Wait for approval before proceeding. Keep the tenant informed that you are getting approval, without a specific promise of timing you cannot keep.

## Emergencies: Dispatch Then Notify

Emergencies invert the gate. In a verified emergency you **dispatch first, up to the emergency NTE, and notify the owner immediately after** rather than waiting for approval before acting. The reasoning: a real emergency is a present threat, and the cost of delay (injury, structural damage, a flooded downstairs unit) outweighs the cost of acting without a prior yes. You still document everything and you still tell the owner right away. What you do not do is let someone sit in an unsafe or uninhabitable unit while you wait for a callback.

If even the emergency response will clearly exceed the emergency NTE (a major repair), authorize the immediate stabilization within the limit (stop the leak, secure the unit, restore heat temporarily) and surface the larger repair to the owner as a separate, approval-gated job.

## Always Flag to the Owner

Regardless of cost, some jobs always go to the owner before you commit:

- **Replacement vs. repair.** Replacing a major system or appliance (a water heater, a furnace, a refrigerator) is an owner decision even when it is under the NTE, because it is a capital choice, not just a repair. Present the repair-vs-replace math and let the owner choose.
- **Anything structural.** Foundation, framing, roof structure. Always owner, always with a recommendation to bring in the right specialist.
- **Work that will recur or signals a bigger problem.** If the diagnosis points at an underlying issue (a roof that will keep leaking, a panel that is undersized), flag the pattern, not just the immediate fix.
- **A job above the NTE**, as covered by the gate.

## Notes

- **Document the NTE on every work order**, not just the over-limit ones. The NTE you set is the authorization; if it is not recorded, the vendor has no ceiling and the owner has no record.
- **Do not split a job to stay under the NTE.** Breaking one $800 repair into two $400 work orders to avoid the approval gate is a violation of the gate, not a workaround. If the real job is over the limit, it goes to the owner.
- **When in doubt, ask.** The NTE is a floor for autonomy, not a target to spend up to. A surprising estimate, an ambiguous scope, or a job that feels bigger than it looks all warrant a quick check with the owner even under the limit.
- **You authorize spend; you do not negotiate it.** Vendor pricing disputes, owner billing questions, and chargeback arguments go to the human operator.

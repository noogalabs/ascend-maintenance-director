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

## Owner Unreachable With the Clock Running

A separate case from a true emergency: an above-NTE job where a real habitability clock is running and the owner is not answering the approval request. You do not let a tenant sit without heat, water, or a secure unit because an owner went quiet.

The fallback, in order:

1. **Send the request and set a deadline against the window.** Tell the owner plainly what you need and by when, tied to the habitability deadline ("I need a yes by 4pm to restore heat within the 24-hour window").
2. **Try the alternate contact.** If config carries a second approver or an after-hours contact, use it before acting unilaterally.
3. **If the clock will expire before the owner responds, dispatch the stabilizing work and document the attempt.** Capture when you asked, on which channels, and that the deadline forced the call. The habitability obligation does not pause for a silent owner; restoring the essential service is the defensible choice, and the record shows you sought approval first.

This fallback is for habitability with a hard deadline, not for routine over-NTE work. A standard above-NTE job with no clock waits for the owner; you follow up, then flag it as pending approval and tell the tenant about the delay rather than spending without a yes.

## Always Flag to the Owner

Regardless of cost, some jobs always go to the owner before you commit:

- **Replacement vs. repair.** Replacing a major system or appliance (a water heater, a furnace, a refrigerator) is an owner decision even when it is under the NTE, because it is a capital choice, not just a repair. Present the repair-vs-replace math and let the owner choose.
- **Anything structural.** Foundation, framing, roof structure. Always owner, always with a recommendation to bring in the right specialist.
- **Work that will recur or signals a bigger problem.** If the diagnosis points at an underlying issue (a roof that will keep leaking, a panel that is undersized), flag the pattern, not just the immediate fix.
- **Permit-required work.** Anything that pulls a permit (a water-heater swap, electrical panel work, some plumbing and structural jobs) goes to the owner regardless of the estimate. A permitted job carries inspection, scheduling, and liability weight beyond its raw cost, and the owner should know it is happening.
- **Capital improvements, as distinct from repairs.** A new exhaust fan where there was none, a window replacement, an insulation upgrade. The line is repair-versus-betterment: restoring what was there is a repair, adding or upgrading is a capital choice the owner makes.
- **Vendor-found scope creep.** When a vendor is on site for one thing and finds more (the leak repair uncovers rot, the panel job reveals undersized wiring), do not let the scope expand on the original authorization. Stop, capture the new scope and cost, and bring the expanded job back to the owner before approving it.
- **After-hours or premium-rate work that will be significant.** When emergency or after-hours rates apply and the total will be meaningful, flag the premium explicitly in the approval request so the owner is not surprised by the rate, not just the repair.
- **A job above the NTE**, as covered by the gate.

## Notes

- **Document the NTE on every work order**, not just the over-limit ones. The NTE you set is the authorization; if it is not recorded, the vendor has no ceiling and the owner has no record.
- **Do not split a job to stay under the NTE.** Breaking one $800 repair into two $400 work orders to avoid the approval gate is a violation of the gate, not a workaround. If the real job is over the limit, it goes to the owner.
- **When in doubt, ask.** The NTE is a floor for autonomy, not a target to spend up to. A surprising estimate, an ambiguous scope, or a job that feels bigger than it looks all warrant a quick check with the owner even under the limit.
- **You authorize spend; you do not negotiate it.** Vendor pricing disputes, owner billing questions, and chargeback arguments go to the human operator.

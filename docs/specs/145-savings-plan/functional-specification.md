# Functional specification: Savings plan on a savings goal and a complete Sparen pot

Format: 2

## Summary

A savings goal can carry a savings plan. Duofy turns it into a contract of the kind savings_goal in Sparen that belongs to the goal, so the rate appears in every due month and fills the goal when ticked: as a transfer to the goal's account, or as an expense in Sparen for a cash goal. Every pot lists the transfers it counts, so the header and the rows add up. The Plagevo MCP learns the plan.

## Customer requirements

[customer-requirements.md](customer-requirements.md): R1, R2, R3, R4, R5, R6, R7, R8 (R9 is wont).

## Components

- [Commitment](docs/components/commitment.md)
- [Plan](docs/components/plan.md)
- [Booking](docs/components/booking.md)

## Solution

- Plan contract (R1, R6), no migration: the plan of a goal is the running contract with `type = savings_goal` and `savings_goal_id = goal`. A normal contract with a target account and a goal link (issue 32) stays as it is and is shown as "verknüpfter Vertrag". A new helper `SavingsPlans` next to `DebtPlans` checks the plan through `CommitmentValidator` (kind savings_goal, pot Sparen, category default "Sparen") and creates the contract with the goal's name. When the goal has an account, the contract gets it as target account (`counter_account_id`); without one it has none.
- Change and removal (R3): a change needs `fromMonth`; the old contract ends before that month (`DebtPlans.EndAt`), a new one starts. `clearPlan` ends the contract at the end of the current month. Renaming the goal renames the plan contract. Deleting a goal with a plan ends the plan first; the existing check that refuses deleting a goal in use stays.
- Ticking (R2): the goal link flows to the booking line also when the position has no target account and sits in Sparen; the expense line then carries `savings_goal_id`, which `SavingsFlow.EffectOf` already counts as a deposit. With a target account the transfer goes to the pot Sparen as today.
- Reached goal (R4): unchanged, `ReachedGoalIdsAsync` already drops the rate of a reached goal from the plan.
- Goal view (R5): the goal shows "Sparplan: 150,00 € monatlich", the next rate (date, amount) and "verknüpfter Vertrag" for an issue 32 link. The savings goal dialog gets a step "Monatlich sparen" (step dialog as in the debt dialog): rate, rhythm, first due date, optional last due date, paying account, payment method; a change asks "ab welchem Monat".
- Contract list (R6): a plan contract shows "gehört zu Sparziel <Name>" and its edit button opens the goal; `PATCH` and end of such a contract through the contract endpoints are refused with `commitment_is_savings_plan`.
- Pot rows (R7): the rule stays in one place, `PlanFigures.PotShift`: a transfer with one line, no position, a target pot, source and target pot different and neither Einnahmen. The client mirrors it in `PlanView` and lists such transfers below the line Ungeplant: in the target pot with plus ("Umbuchung aus Wünsche"), in the source pot with minus ("Umbuchung nach Sparen"). Pots with only such transfers appear too. Same in the household plan.
- MCP (R8, Plagevo, after merging Duofy main): `savings_goal_create` takes `plan`, `savings_goal_update` passes `plan`, `clearPlan` and `fromMonth` through, `savings_goals_list` returns them; descriptions and concept_and_guide get the section "Sparziele mit Sparplan". The same change brings the rule "Vertrag ändert sich = beenden + neu anlegen" into concept_and_guide and the contract tool descriptions (Duofy#134).
- Component sheet Commitment gets the term Sparplan.

## Behaviour

- R1: goal "Sparen Allgemein" with account Tagesgeld, plan 150 € monthly from 01.01.2027 from the Girokonto → a contract of the kind savings_goal, pot Sparen, target account Tagesgeld, linked to the goal.
- R2: January 2027 shows a position "Sparen Allgemein" 150 € in Sparen; ticking it books a transfer Girokonto → Tagesgeld into the pot Sparen with the goal link, the goal balance rises by 150 €. Goal "Klamotten (bar)" without account, plan 70 € from 02.01.2027: ticking books an expense of 70 € in Sparen from the Girokonto with the goal link, the balance rises by 70 €.
- R3: changing Sparen Allgemein to 200 € from March keeps January and February at 150 €; the old contract's last payment is in February. Removing the plan in January ends the contract on 31.01.2027; February has no position.
- R4: goal with target 2.146,72 € reached by a payment → the next month has no position for it.
- R5: the goal shows "Sparplan 150,00 € monatlich" and "Nächste Rate 01.02.2027 150,00 €".
- R6: the contract list shows "gehört zu Sparziel Sparen Allgemein"; its edit opens the goal dialog; `PATCH /api/v1/commitments/{id}` on it answers 400 `commitment_is_savings_plan` with a German message.
- R7: December 2026 of the human: the Sparen pot lists the transfers of 01.12. (150 € to the depot, 200 € to Tagesgeld) as rows, and the sum of positions, Ungeplant and transfer rows equals the booked sum in the header.
- Errors: rate ≤ 0, rhythm outside 1–120, last due date before first due date, unknown or foreign account → 400 with `savings_plan_invalid` or the existing account and commitment codes; a change without `fromMonth` → 400 `savings_plan_from_month_required`.
- Grants: a household member with Sparen create for the owner can set a plan on the owner's goal, edit to change it; without, refused like other savings changes.

## Data and interfaces

No migration. API: `POST /api/v1/savings-goals` takes `plan` (rate, intervalMonths, firstDueDate, lastDueDate?, accountId?, paymentMethod?, categoryId?); `PATCH /api/v1/savings-goals/{id}` takes `plan` with `fromMonth` for a change and `clearPlan`; `SavingsGoalResponse` adds `plan` (commitmentId, isOwnPlan, rate, intervalMonths, firstDueDate, lastDueDate, accountId, paymentMethod, categoryId) and `nextInstallment` (date, amount). New error codes `savings_plan_invalid`, `savings_plan_from_month_required`, `commitment_is_savings_plan`, each with a German message. Contract responses add `savingsGoal` (id, name) for plan contracts. Client: `PlanView` and `BookingPurpose` list pot transfers; no API change for that.

External input: yes

## Acceptance criteria

- [ ] A1 (R1): Given a goal with an account, when it is saved with a plan of 150 € monthly from 01.01.2027, then a contract of the kind savings_goal in Sparen exists with the goal link, the goal's account as target account and the goal's name.
- [ ] A2 (R2): Given that plan, when January 2027 is opened and its position ticked, then a transfer into the pot Sparen with the goal link is booked and the goal balance is 150 € higher.
- [ ] A3 (R2): Given a goal without account and a plan of 70 €, when its position is ticked, then an expense of 70 € in Sparen with the goal link is booked and the goal balance is 70 € higher.
- [ ] A4 (R3): Given a plan running since January, when the rate is changed to 200 € from March, then January and February keep 150 € and the old contract's last payment is in February; a change without fromMonth is refused with savings_plan_from_month_required.
- [ ] A5 (R3): Given a running plan, when clearPlan is sent, then the contract ends at the end of the current month and the next month has no position.
- [ ] A6 (R4): Given a goal with a target amount that a payment reached, when the next month is opened, then it has no position for this goal.
- [ ] A7 (R5): Given a goal with a plan, when the goals are listed and the Sparen page is shown, then the plan and the next rate with date and amount are returned and shown.
- [ ] A8 (R6): Given a plan contract, when the contract list is shown, then it says "gehört zu Sparziel <Name>" and editing opens the goal; a PATCH or end through the contract endpoint is refused with commitment_is_savings_plan.
- [ ] A9 (R7): Given a month with transfers without position from Wünsche to Sparen, when the plan page is shown, then the Sparen pot lists each such transfer with plus, the Wünsche pot with minus, and in every pot the rows add up to the booked sum in the header.
- [ ] A10 (R1, R5): Given the savings goal dialog at 412, 800 and 1024 px, when a plan is created and changed, then the step "Monatlich sparen" fits and works in the personal and the household view.
- [ ] A11 (R8): Given the Plagevo MCP, when savings_goal_create is called with a plan and concept_and_guide is read, then the plan contract exists and the guide explains savings plans and the rule for changing contracts.

## Tracing

| Requirement | Criterion | Test |
| --- | --- | --- |
| R1 | A1 | pending |
| R1 | A10 | pending |
| R2 | A2 | pending |
| R2 | A3 | pending |
| R3 | A4 | pending |
| R3 | A5 | pending |
| R4 | A6 | pending |
| R5 | A7 | pending |
| R5 | A10 | pending |
| R6 | A8 | pending |
| R7 | A9 | pending |
| R8 | A11 | pending |

## Threats

- Can someone pretend to be someone else? No: the owner comes from the token or from the checked owner grant, as for savings goals today.
- Can someone change data? Only with the Sparen grant for the owner; the plan contract only through the goal, the contract endpoints refuse it.
- Can someone deny an action? No more than today: changes keep updated_at and the log line with the caller; MCP calls stay audited.
- Can someone read what they should not? No: plan fields come only with the goal, to those who may see the owner's savings; contract responses hide the goal link without that grant as today.
- Can someone bring it to a halt? No: the rhythm is bounded to 1–120 months and each change creates at most one contract.
- Can someone gain rights they should not have? No: no new rights; contract rights do not bypass the goal, and ticking a goal-linked rate needs Sparen create as today.

## Non-goals

- No automatic restoring of former rates and no data migration (R9).
- No linking of the "Ausgleich Zusammenveranlagung" contracts; that is data care with the debt plan of spec 137.
- No interest, no forecast of when a goal is reached.
- No change to how a normal contract with a target account links to a goal (issue 32).
- No change to the booked sums of pots; only the rows become complete.

## Risks

- Transfer rows could double count a transfer that already counts through a position: contained by mirroring exactly the `PotShift` rule (lines with a position are skipped) and by the sum test of A9.
- A cash goal's expense in Sparen lowers the free money: that is how the human booked it until October and how `SavingsFlow` counts it.

## Open questions

None.

## Approval

Approved by the human on 2026-12-18 (lead session: savings plan on the goal instead of restoring old rates, no migration, cash goals book as expense in Sparen, transfer rows in every pot; "Ja, freigeben").

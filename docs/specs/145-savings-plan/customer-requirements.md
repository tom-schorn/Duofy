# Customer requirements: Savings plan on a savings goal and a complete Sparen pot

Format: 2

## Background

The human keeps four savings goals under Sparen: Insolvenz und Gerichtskosten (200 € a month), Sparen Allgemein (150 €), Klamotten (bar, 70 €) and Klimaanlage (bar, 25 €) (Duofy#145, 18.12.2026). Until October 2026 their rates stood in the plan, but only because they were created by hand per month while backfilling the old tool; they never had a contract. Since November nothing puts them into the plan: a savings goal has no rate, so unlike a contract it creates no position. The contract dialog offers only Vertrag and Einnahme, and the backend links a goal only to a normal contract with a target account, so cash goals cannot be linked at all.

In addition, the Sparen pot counts transfers without a position in its booked sum but does not list them: the December header says "50,00 € von 491,64 € überzogen" while only one 50 € row is visible.

The human, 18.12.2026: "Es gibt extra einen Bereich für Schulden und Sparen und dort sind sie angelegt, aber sie tauchen eben nicht auf wie zum Beispiel Verträge."

## Goal

A savings goal carries its own monthly rate, which appears in the plan like a contract, in the pot Sparen, and fills the goal when ticked. The Sparen pot shows every booking it counts, so header and rows add up.

## Users

Every Duofy user who saves towards goals, with a savings account or in cash; household members with grants on savings. The Plagevo assistant that manages the human's finances over the MCP.

## Requirements

R1 (must): A savings goal can carry a savings plan: rate, rhythm in months, first due date, optional last due date, paying account and payment method — because the goals already exist under Sparen and should not need a separate contract.
R2 (must): The plan creates the positions in the pot Sparen, linked to the goal; ticking a position adds the rate to the goal: as a transfer to the goal's account when it has one, as an expense in Sparen when it has none (cash envelope) — because two of the four goals are cash and were booked that way until October.
R3 (must): Changing the plan never changes past months: from the chosen month on, the old plan contract ends and a new one starts; removing the plan ends it at the end of the current month — because past months must stay as they were (human decision 11.11.2026 for contracts).
R4 (should): Once a goal with a target amount is reached, the plan asks for no further rate — because saving beyond the target is not planned.
R5 (must): The goal shows its rate and the next due rate — because the human wants to see at the goal what is planned.
R6 (must): The plan contract appears in the contract list as belonging to the goal and is changed only through the goal — because two places to edit one plan would drift apart (same rule as spec 137).
R7 (must): The Sparen pot, and every other pot, lists every booking that counts in its booked sum, transfers into or out of the pot included — because header and rows must add up.
R8 (must): The Plagevo MCP covers the plan: savings goal tools take and return it, and concept_and_guide explains it — because the assistant reported the gap and works through these tools.
R9 (wont): Restoring the former savings rates automatically — because they never existed as contracts; the human sets the four plans once after the release.

## Constraints

Repository: Duofy for app and backend (R1-R7); Plagevo for the MCP part (R8) after Duofy main is merged into plagevo. No database migration: the plan contract is the running contract of the kind savings_goal linked to the goal. Grants on savings as today (area Sparen). Behaviour and screens follow the installment plan of debts (spec 137).

## Open questions

None.

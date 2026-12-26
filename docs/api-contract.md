# API contract (draft v1)

Status: draft, for team review. Money values are integers in paise.

## Auth (M2)
- POST /api/auth/register: body { name, email, password } → { token, user }
- POST /api/auth/login: body { email, password } → { token, user }

## Transactions (M2)
- GET /api/transactions: → [{ id, type, amountPaise, category, description, date }]
- POST /api/transactions: body { type, amountPaise, category, description, date } → transaction
- POST /api/transactions/import: CSV upload → { imported, skipped }

## Budgets and goals (M2)
- PUT /api/budgets: body { category, month, year, limitPaise } → budget
- POST /api/goals: body { goalName, targetAmountPaise, deadline } → goal

## Dashboard (M1 uses, M2 provides)
- GET /api/dashboard?month=YYYY-MM → { inflowPaise, outflowPaise, categoryTotals, budgetUsage, savingsProgress }

## Predictions (M3)
- POST /predict (FastAPI): body { userId, period, history } → { period, predictedAmountPaise, modelName, modelVersion }

## Scenarios and twin (M4)
- POST /api/scenarios/simulate: body { startingBalancePaise, monthlyIncomePaise, monthlyExpensePaise, months, extraSpendPaise } → [{ month, balancePaise }]

## Open questions for the team
- Confirm the field names above with M2 and M3.
- Confirm the prediction response format with M3.

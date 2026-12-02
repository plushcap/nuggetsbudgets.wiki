# How Nuggets budgets

Nuggets is built around one idea, said two ways:

> **Every dollar has a purpose, and every spend has a budget.**

It's envelope budgeting for a family: a plan for each month that gives every dollar of income
a job, a household that sorts each transaction into that plan, and envelopes that are backed by
real money in a real savings account. This page explains the method. To put it into practice,
see [[Recommended accounts|Recommended-accounts]].

---

## 1. Every dollar has a purpose

Each month starts with a plan. Your income is divided among **budget items** until every
dollar is assigned to one of them. There are a few kinds:

| Kind of item | What it's for | How it counts in the month |
|---|---|---|
| **Income** | Paychecks and other money coming in | What actually came in |
| **Monthly expense** | Spending that recurs every month: groceries, fuel, eating out | What you actually spent |
| **Bill** (a fixed monthly expense) | Rent, utilities, subscriptions | What you spent, and what is still to pay |
| **Envelope** | Money set aside now for spending later: car repairs, holidays, a bill paid once a year | The whole amount planned for it, whether or not it was spent |
| **A Savings line** (a monthly expense) | Money moved to savings: an emergency fund, a down payment | What you moved to savings this month |

A made-up month, with $5,000 of income:

| Item | Kind | Planned |
|---|---|---|
| Rent | Bill | $1,800 |
| Utilities | Bill | $200 |
| Groceries | Monthly expense | $700 |
| Fuel | Monthly expense | $200 |
| Car repairs | Envelope | $150 |
| Holidays | Envelope | $250 |
| Car insurance (paid yearly) | Envelope | $100 |
| Savings | Monthly expense | $1,600 |
| **Total** | | **$5,000** |

The plan adds up to the income: nothing is left without a purpose. The Budget page shows, for
every item, what was planned, what was spent and what is left, with summaries beside it:

- **Plan balance**: the plan's own balance, planned income less planned spending and saving.
  It's **$0** when every dollar has a job.
- **Actual remaining**: what is really left. That's the income received, less what monthly
  expenses spent, less what envelopes were given.
- **Envelope account**: the envelope savings account against what the envelopes hold (see
  section 3).

## 2. Every spend has a budget

Every income and expense transaction is filed under a budget item. Spending ten dollars on
coffee is fine; spending it without knowing which part of the plan paid for it is what the
method avoids.

- **Transfers don't count.** Money moving between your own accounts isn't spending, so a
  transfer (or a credit card payment) gets no budget item.
- **A savings move counts once.** Moving money to savings is a transfer the budget does see,
  on one side: the side you file under your Savings item.
- **Imports wait for a person.** Transactions from your bank arrive marked **needs review** and
  wait on the **Tasks** page until someone confirms where they belong. Merchants and budget
  matching rules fill in the likely item, so confirming is usually one click, and a
  transaction can be **split** across several items.

## 3. Envelopes are real money

An envelope is money you've set aside but not yet spent. In Nuggets it isn't just a number on
a page: all the envelopes share **one high-yield savings account**, the **envelope account**.

- **Envelope money earns interest** while it waits for the car repair or the holiday.
- **Envelope spending is paid as usual**, from your everyday account, filed under its envelope.
- **At month end, the net moves.** What the envelopes were given, less what they spent, moves
  from your everyday account into the envelope account (or back, if they spent more).
- **The account and the envelopes agree.** The envelope account's balance should equal the
  total of every envelope's balance. When it does, every envelope is backed by money in the
  bank.

An envelope keeps its balance from month to month, so a $100-a-month insurance envelope holds
$1,200 when the yearly bill arrives.

## 4. The month is a cycle

1. **Plan.** Create the month's budget period. Each item with a default amount gets it, and you
   adjust the plan until every dollar has a purpose.
2. **Spend and sort.** Transactions arrive from your bank or are entered by hand, and wait on
   the Tasks page for someone to confirm their budget item.
3. **Close out.** The Close-Out page walks through the month:
   - income, spending, and what the envelopes were given;
   - what's left, before and after the bills still to pay;
   - what was overspent;
   - the accounts that should be at zero;
   - the transfer to the envelope account, and its reconciliation.

   Then you **close the month**. A closed month is **read-only**: its plan, and the
   transactions filed under it, can't change, so last month's figures stay what they were
   when you checked them. Close-Out keeps the month's statement as it was at the close. (The
   one thing that can still move: if your bank later corrects the amount of a transaction it
   sent, Nuggets follows the bank, and puts it on the Tasks page for someone to look at.)
   Months close in order, oldest first. A ledger admin can reopen one if something truly
   needs fixing.

## 5. A household budget, kept honestly

- **One shared ledger.** Everyone in the ledger sees and edits all of it. It's a family's
  budget, not a set of private ones.
- **Every change is recorded.** A budget change is kept as an event, with who made it and
  when, rather than overwriting a number, so a month's plan keeps the history of how it
  changed.
- **Savings goals sit beside the budget, not in it.** A goal is a target amount and date on
  the Goals page. Its progress is the balance of the accounts you link to it. The budget
  decides how much to move to savings each month; the goal shows how close you are.

## 6. An agent beside you (optional)

Nuggets includes an MCP server, so an AI agent you trust can work in your ledger: sort
transactions waiting on the Tasks page, explain what it did, ask when it isn't sure, and learn
from your answers. It works within the same rules: it can't change a closed month, and the
budget stays yours to decide.

---

**Next:** [[Recommended accounts|Recommended-accounts]], the bank accounts the method works
best with.

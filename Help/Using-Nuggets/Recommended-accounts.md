# Recommended accounts

Nuggets works with any bank accounts, but [[the method|How-Nuggets-budgets]] is simplest with
two:

| | Account | What it's for |
|---|---|---|
| **1** | **One main checking account** | Everything flows through it: pay comes in, bills and everyday spending go out |
| **2** | **One high-yield savings account**, the **envelope account** | Holds the money in every envelope, earning interest until it's spent |

With just these two, you can always answer two questions at a glance: *is this month on
plan?* (the checking account and the Budget page) and *is every envelope really funded?* (the
savings account's balance against the envelopes').

---

## 1. One main checking account

This is the household's everyday account.

- **Pay goes in here.** Every paycheck and other income lands in this one account, so the
  month's income is all in one place.
- **Everything is paid from here.** Rent, bills, groceries, and envelope spending too: the
  car repair is paid from checking and filed under the *Car repairs* envelope.
- **Credit cards are paid from here.** If you use cards, pay them in full from checking. The
  purchases are filed under budget items as they happen; the payment moves money between your
  own accounts, not spending, so it isn't counted twice.

**Setting it up in Nuggets**

1. **Accounts → Add account**: a checking account. Leave its **Opening balance** empty if
   you'll connect it to your bank (next step): the first sync brings in the bank's history,
   and an opening balance as well would count that history twice.
2. Connect it to your bank under its **Bank connection** (your bank links through SimpleFin;
   see Settings → Bank connection). Before its first sync, turn on **Import automatically**
   and **Adjust the balance automatically**: after each sync, Nuggets then brings the account
   to the bank's balance. Then choose what happens to its imports:
   - **Match merchants**: tidies the bank's payee text into named merchants.
   - **Assign the budget period**: files each imported transaction under the month of its
     date (or under none, for a person to file, if that month is closed).
   - **Assign budget items**: fills in each transaction's budget item from your budget matching
     rules.
   - **Mark as reviewed**: leave this **off** to begin with. Imported transactions then wait
     on the **Tasks** page for someone to confirm them, which is how the household stays
     aware of every spend. Turn it on later, if you like, once the rules file almost
     everything correctly.
   - **Default assignee**: who sorts this account's imports on the Tasks page.
3. Leave **Envelope account** and **Zero balance at month-end** off for this account.

## 2. One high-yield savings account: the envelope account

Envelopes are money set aside now for spending later: car repairs, holidays, a bill paid once
a year. In Nuggets, all of that money sits together in one real savings account, so it earns
interest while it waits, and the bank balance proves the envelopes are funded.

Choose an account that:

- **pays a good rate**, since envelope balances can grow to thousands;
- **moves money to and from your checking account easily**, as you'll transfer between them
  once a month;
- **is used for nothing else.** If other savings share it, its balance can't be compared with
  the envelopes.

**Setting it up in Nuggets**

1. **Accounts → Add account**: a savings account, set up like the checking account: no
   opening balance, then connected under **Bank connection** with **Adjust the balance
   automatically** on before its first sync. This matters most here: Nuggets counts the
   account's money from its transactions, and the envelopes reconcile only when that matches
   the bank's balance.
2. Turn on **Envelope account** (on the account's edit page, under **Budgeting**; on Add
   account it's under **More**). Its note says it: *where your envelope savings sit:
   Close-Out compares its balance with them. One per ledger.*
3. Set its **Default transfer account** to your main checking account. Close-Out then fills it
   in as the other side of the month's transfer.
4. **If you already have envelope money saved,** give each envelope a **starting balance** for
   what it held before you started with Nuggets, so the envelopes add up to the account's
   balance from day one.

**Using it, month by month**

- **Don't spend from it.** Pay envelope expenses from checking, and file them under their
  envelope. The savings account only ever trades with checking.
- **Reconcile at month end.** On **Close-Out**, **Reconcile envelopes** compares the account
  (**Actual**: its money through the month) with what the envelopes hold (**Expected**). The
  **Variance** between them is usually what the envelopes were given this month, less what
  they spent.
- **Move the difference.** When the account is short, **Deposit shortfall** records a
  transfer of exactly that amount from your checking account, filed under the month, so it
  counts for the month even when you make it in the first days of the next. If the envelopes
  spent more than they were given, the account holds too much, and **Withdraw excess** moves
  it back to checking.
- **Record it first, then make it at your bank.** Make the same transfer at your bank within
  a few days. When the accounts sync, Nuggets links the bank's side of it to the transfer you
  recorded (the same amount, posted up to a week later), rather than adding it twice. If the
  bank's transfer has already arrived in Nuggets, don't record another: file the ones that
  arrived under the month instead.
- **Interest is income.** The interest the account pays also leaves it holding more than the
  envelopes. File it under an Income item, such as *Interest*, then **Withdraw excess** to
  move it to checking, where the budget can give it a purpose.

The month's reconcile check passes only when the variance is zero, to the cent: then every
envelope is backed by real money.

Because each envelope keeps its balance from month to month, a $100-a-month insurance envelope
holds $1,200 in the savings account by the time the yearly bill arrives, and it's paid from
checking with the money moved back at Close-Out.

---

## Adding more later

The two-account setup is a starting point. Others fit around it:

- **Credit cards**: add each card as an account, so its purchases are filed under budget
  items like any other spending; a payment to it from checking is a payment, which the budget
  leaves out. If you pay the card off each month, turn on **Zero balance at month-end** and
  set its **Default pay-from account** to checking: on Close-Out, the card's **Post
  transfer** then opens the month's payment from checking, ready to record.
- **Long-term savings** (an emergency fund, a down payment): keep these out of the envelope
  account, in a savings account of their own, so the envelope account keeps reconciling.
  Move money to it with a **savings move** filed under your *Savings* budget item, and track
  it with a goal on the **Goals** page.
- **Investment and retirement accounts**: add them for net worth and the retirement plan.
  They don't take part in the monthly budget.

Back to [[Installation and Setup|Installation-and-Setup]] ·
[[How Nuggets budgets|How-Nuggets-budgets]]

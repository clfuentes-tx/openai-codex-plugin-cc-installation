# Family board: short design

**Status:** built (`family-board/index.html`)

**Why:** One place for a family to track the adults' habits and a young child's chores, in the style of Skylight's chore chart.

**Who uses it:** One parent runs it on a shared iPad; it also works on a phone.

## What it does
- One full-height colored column per person, with big picture tiles. Tap to check off, tap again to undo.
- Items sit in sections: AM, PM, Weekly, Core, Self care. Each section shows daily and weekly percentages.
- An item repeats on chosen weekdays, or a number of times a week on any days.
- Adults: a streak per habit, and an "In the lead" or "Tied" badge comparing the week's Core section.
- Child: a celebration when the day's chores are done, and a weekly allowance earned at a goal percentage, reset every Sunday.
- Progress bars for the day and the week stay pinned to the bottom.
- Day view and Week view. Items, names and the allowance are edited on the board itself.

## Not in this version
PIN, approval step, reminders, calendar, moving real money, skipping school breaks.

## How it works
- One HTML file, run as a private Claude artifact with the `db` capability. It needs that database, so opened on its own it shows no board.
- Names, habits and check-offs live only in the artifact's database, never in this repository.
- Collections: `people`, `items`, `log` (one document per person per month), `rewards`, `spent`.

## Approaches considered
1. Private page in a Claude account: least setup, syncs across devices. **Chosen.**
2. Separately hosted web app: needs hosting and a database.
3. Native iPad app: most setup, needs Apple's developer tools.

## Builder's calls
- Times-a-week items count toward weekly progress, not daily.
- Weekly totals use the current list of items, so editing the list also changes past weeks' percentages.

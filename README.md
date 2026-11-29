# CEF 345: Software Engineering (individual work)

Practicals and assignments for the CEF 345 course, using the MarketStock case study (a stock and credit book app for Mami Ngum's shop).

**Author:** Webnjoh Ellison Danki Rinwi
**Matricule:** FE25A217
**GitHub:** [@dankiweb](https://github.com/dankiweb)

## Contents

| File | Week | What it is |
|---|---|---|
| `stock.js` | 1 and 2 | Low-stock report, stock value and profit calculations in Node.js |
| `marketstock-usecases.drawio.svg` | 4 | Use case diagram (Owner, Assistant, MarketStock) |
| `marketstock-erd.drawio.svg` | 5 | Entity-relationship diagram of the seven tables |
| `schema.sql` | 5 | `CREATE TABLE` statements for `sales` and `sale_items` |
| `repayment-sequence.drawio.svg` | 6 | Sequence diagram for "Record a repayment" |
| `marketstock.pod` and Gantt screenshot | 3 | ProjectLibre schedule |

Remove any row for a file you have not made yet.

## Requirements

- [Node.js](https://nodejs.org) v22.5 or higher
- [Git](https://git-scm.com)
- VS Code with the Draw.io Integration extension

## How to run

```bash
git clone https://github.com/dankiweb/cef345-week1.git
cd cef345-week1
node stock.js
```

Expected output:

```
Products to restock:
- Groundnut oil (1 L): 1 left
- Sugar (1 kg): 0 left
Stock value at buying price: 112100 XAF
Highest profit per unit: Rice (50 kg bag) (2500 XAF)
Out of stock:
- Sugar (1 kg)
Stock value at selling price: 125300 XAF
Profit if everything is sold: 13200 XAF
```

The numbers change if you changed the quantities during the Week 2 merge exercise.

## Checking the SQL

`schema.sql` needs the `users`, `customers` and `products` tables to exist first. To test it with temporary stand-ins:

```bash
python -c "import sqlite3; c=sqlite3.connect(':memory:'); c.executescript('CREATE TABLE users(id INTEGER PRIMARY KEY); CREATE TABLE customers(id INTEGER PRIMARY KEY); CREATE TABLE products(id INTEGER PRIMARY KEY);'); c.executescript(open('schema.sql').read()); print('OK')"
```

## Git workflow

Work follows GitHub flow: pull `main`, create a branch for one task, commit, push, open a pull request, get a review, merge, delete the branch.

Commit messages use the imperative, for example `Add stock report script`.

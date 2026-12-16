# AI Workshop - OpenEdge ABL Project

A training/workshop project demonstrating the OpenEdge ABL Business Entity
architecture pattern against the `sports2000` database.

## What this is

The project shows a layered data-access design in OpenEdge ABL 12.8:

- **UI layer** — AppBuilder window files (`src/CustomerWin.w`, `src/ItemWin.w`)
- **Business Entity layer** — `business.CustomerEntity` (inherits `OpenEdge.BusinessLogic.BusinessEntity`)
- **Factory** — `business.EntityFactory`, a singleton that manages entity instances
- **Dataset definition** — `business/CustomerDataset.i` defining `ttCustomer` / `dsCustomer`

See [doc/business-entity-pattern.md](doc/business-entity-pattern.md) for the full
architecture guide, CRUD patterns, and refactoring walkthrough.

## Project layout

| Path | Contents |
|---|---|
| `src/business/` | Business entity classes and dataset include |
| `src/*.w` | AppBuilder UI windows |
| `dump/sports2000.df` | `sports2000` schema (schema of record) |
| `.windsurf/rules/` | ABL syntax and database conventions |
| `.windsurf/workflows/` | Code-generation workflows |
| `openedge-project.json` | OE 12.8 project configuration |

## Requirements

- OpenEdge 12.8
- The `sports2000` database (build with the PCT `db` target in `build.xml`)

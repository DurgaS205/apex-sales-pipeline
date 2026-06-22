# Apex Sales Pipeline

A sales pipeline / CRM-style dashboard built with **Oracle APEX 26.1.1**. It tracks leads and opportunities, surfaces key metrics on dashboard cards (Total Leads, Qualified Leads, Open Opportunities, Won/Lost Deal Value), and lets you click a card to drill into a filtered report of the underlying records.

## Live demo

You can try the app directly, no login required:

**[Launch Sales Pipeline Tracker](https://oracleapex.com/ords/r/durgs/sales-pipeline-tracker2/home)**

> This is a public-access link — no Oracle APEX account or workspace login needed. Click a dashboard card on the Home page to drill into a filtered view of the underlying leads/opportunities.

## Features

- **Dashboard cards** (Home page) showing live counts/values:
  - Total Leads
  - Qualified Leads
  - Open Opportunities
  - Won Deals Value
  - Lost Deals Value
- **Click-through filtering** — clicking a card navigates to the Sales Management page and filters the report to just that segment (e.g. clicking "Won Deals Value" shows only won deals).
- **Sales Management report** — Interactive Report showing Lead Name, Company Name, Deal Value, and Stage, dynamically filtered based on which card was clicked (or showing everything when visited directly).

## Tech stack

- Oracle APEX 26.1.1
- Oracle SQL (Cards region SQL, Interactive Report with bind-variable filtering)
- Tables: `LEADS`, `OPPORTUNITIES`, and a joined view/table `SALES_OPPORTUNITIES3` combining both

## Project structure

```
.apex/                          APEX metadata
application.apx                 Application definition
pages/                          Individual page exports (Home, Sales Management, Pipeline View, etc.)
shared-components/              Themes, static files, LOVs, lists, authentication
deployments/                    Deployment configuration
```

## Importing into your own workspace

If you'd like to install this app in your own APEX workspace rather than using the live demo above:

1. In App Builder, go to **App Builder → Import**.
2. Upload `application.apx` (or the full exported file set).
3. Follow the install wizard to assign a new Application ID and run the install.
4. You'll also need to create the underlying tables (`LEADS`, `OPPORTUNITIES`) and the `SALES_OPPORTUNITIES3` view/table with matching column names for the app to function correctly.

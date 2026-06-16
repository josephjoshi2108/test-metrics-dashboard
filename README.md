# Interactive Test Metrics Dashboard

This project is a functional prototype of an interactive QA test metrics dashboard.

## Objective

The goal of this dashboard is to visualize key software testing metrics and provide quick insights into test execution status, defect trends, and automation coverage.

## Technology Used

- HTML
- CSS
- JavaScript
- Chart.js

Chart.js is used to create simple and clear dashboard visualizations.

## Files Included

- `index.html` - Interactive dashboard prototype
- `README.md` - Setup and usage instructions

## Metrics Displayed

The dashboard displays the following test metrics:

1. Total test cases
2. Pass rate
3. Total defects
4. Automation coverage
5. Test execution status
6. Defects by severity
7. Defects by module

## Interactive Feature

The dashboard includes a module filter.

Users can filter metrics by:

- All Modules
- Login
- Payment
- Checkout
- Search

When a module is selected, the dashboard cards and charts update dynamically.

## Dataset

The dashboard uses synthetic test execution and defect data inside the JavaScript section of `index.html`.

The data includes:

- Module
- Test status
- Automation type
- Defect severity

## How to Run

Open `index.html` directly in a web browser.

Or use VS Code Live Server:

1. Open the project folder in VS Code.
2. Right-click `index.html`.
3. Select `Open with Live Server`.

## Dashboard Summary

This dashboard helps QA teams quickly understand test execution quality, defect severity distribution, automation coverage, and module-level testing status.

## Notes

This is a lightweight prototype built using static HTML, CSS, JavaScript, and Chart.js. No backend server or database is required.
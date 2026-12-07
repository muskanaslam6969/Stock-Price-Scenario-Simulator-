# Define Your Risk™ — Stock Price Scenario Simulator

An interactive educational dashboard for exploring hypothetical stock-price scenarios using historical Pakistan Stock Exchange (PSX) Cement Sector data.

## Features

- Select from 10 PSX Cement Sector companies.
- Explore historical daily Open, High, Low, and Close prices.
- Adjust annual drift, annual volatility, simulation horizon, and number of paths.
- Generate hypothetical future price paths using Geometric Brownian Motion (GBM) / Monte Carlo simulation.
- View a simulated-path chart, terminal-price distribution, median price, 5th-percentile price, and probability of finishing below the starting price.
- Responsive layout for desktop and mobile.

## Technology

- HTML5
- CSS3
- JavaScript
- Plotly.js (loaded from its public CDN)

## Run locally

Open `index.html` in a modern web browser. An internet connection is required to load Plotly.js from its CDN.

## Deploy with GitHub Pages

1. Upload `index.html` and `README.md` to the root of the repository.
2. Make sure the website file is named exactly `index.html` (lowercase).
3. Open the repository's **Settings** tab.
4. Select **Pages** from the left sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)` folder, then click **Save**.
7. Wait for GitHub Pages to publish the site. The website URL will appear in the Pages section.

## Important note

This dashboard is an educational scenario simulator, not a guaranteed forecast or investment recommendation. Simulated outcomes depend on the selected assumptions and historical data. The dashboard requires an internet connection for Plotly.js charts.

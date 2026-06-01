# Task 2 - n8n Workflow Assignment

## Overview

This workflow generates a cryptocurrency market digest using the CoinGecko API. The workflow is triggered automatically on a schedule, retrieves cryptocurrency market data, filters the results to the top cryptocurrencies, enriches the data using a second API call, evaluates a condition, and generates an output based on the result.

---

## Workflow Architecture

Schedule Trigger → HTTP Request → Code Node → HTTP Request → IF Node → Output Nodes

---

## Nodes Used

### 1. Schedule Trigger

* Runs automatically every hour.
* Acts as the workflow entry point.

### 2. HTTP Request (API Call #1)

* Method: GET
* Source: CoinGecko Markets API
* Retrieves cryptocurrency market data.

### 3. Code Node (Transformation)

* Filters the API response.
* Extracts the top 5 cryptocurrencies.
* Keeps only relevant fields:

  * Coin ID
  * Name
  * Symbol
  * Current Price
  * Market Cap
  * 24-Hour Price Change

### 4. HTTP Request (API Call #2)

* Method: GET
* Source: CoinGecko Coin Details API
* Fetches detailed information for each cryptocurrency returned by the transformation step.

### 5. IF Node (Conditional Logic)

* Evaluates cryptocurrency performance using:

  market_data.price_change_percentage_24h

* Routes data to:

  * TRUE branch when condition is met.
  * FALSE branch when condition is not met.

### 6. Output Nodes

* TRUE Branch:

  * Generates an alert output.
* FALSE Branch:

  * Generates a no-alert output.

---

## APIs Used

### API #1

CoinGecko Markets Endpoint

https://api.coingecko.com/api/v3/coins/markets

Purpose:

* Retrieve cryptocurrency market data.

### API #2

CoinGecko Coin Details Endpoint

https://api.coingecko.com/api/v3/coins/{id}

Purpose:

* Retrieve detailed cryptocurrency information.

---

## Data Transformation

The workflow transforms the raw CoinGecko response by:

* Filtering to the top 5 cryptocurrencies.
* Removing unnecessary fields.
* Retaining only the fields required for analysis and decision making.

---

## Conditional Logic

The IF node evaluates cryptocurrency performance using the 24-hour price change percentage.

Based on the result:

* TRUE branch generates an alert.
* FALSE branch generates a no-alert response.

---

## Error Handling

To prevent silent workflow failures:

* HTTP Request nodes are configured with error handling enabled.
* Workflow execution continues gracefully when API requests fail.
* Errors can be reviewed from execution logs.

---

## Deliverables Included

1. n8n Workflow JSON Export

   * Task2_Workflow_Divyshekhar.json

2. Workflow Screenshot

   * workflow.png

3. Execution Screenshot

   * execution.png

4. README

   * README.md

---

## Author

Divyshekhar Sinha


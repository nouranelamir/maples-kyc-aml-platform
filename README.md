# Maples KYC/AML Automation Platform

AI-powered investor screening and compliance platform built for Maples Group ($480B AUM) as the McGill MMA capstone project.

**Impact:** $1.39M projected annual savings · 287% three-year ROI · investor onboarding cut from 3 months to 10 days · false-positive alerts reduced by 50%.

📖 **Full case study:** [nouran-elamir.com/maples](https://nouran-elamir.com/maples)

## What it does

- Reads and extracts data from investment documents automatically (Azure OpenAI)
- Screens investor names against regulatory and sanctions databases
- Calculates risk scores (XGBoost) and surfaces cases to compliance analysts in a single React interface
- AI handles the routine; humans make the decisions

## Architecture

Five-layer design: 1. ingestion (Azure Data Lake Gen2) 2. processing (Databricks) 3. AI/ML (Azure OpenAI, XGBoost) 4. serving 5. presentation (React, Power BI).


## Tech stack

`Azure Data Lake Gen2` `Databricks` `Azure OpenAI` `XGBoost` `React` `Power BI`

## Status

The production system was delivered to the client in April 2026; client data and proprietary components are excluded under the project SOW.

---
*Nouran ElAmir — Team Lead & Data Strategist · [nouran-elamir.com](https://nouran-elamir.com)*

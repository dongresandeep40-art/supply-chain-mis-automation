# supply-chain-mis-automation
End-to-End automated Supply Chain MIS reporting pipeline using MySQL, n8n, Google Gemini AI, and Power BI.  
# Automated Supply Chain MIS & KPI Reporting Pipeline

## Overview
An end-to-end automated Management Information System (MIS) that extracts raw logistics data from MySQL, aggregates hub and carrier performance KPIs, generates an executive summary using Google Gemini AI, and delivers a formatted HTML report daily via Gmail SMTP—paired with an interactive Power BI dashboard.

## Tech Stack
- **Database:** MySQL 8.0 (Data cleaning, `DATEDIFF`, `STR_TO_DATE`, KPI aggregations)
- **Workflow Automation:** n8n (Schedule Trigger, MySQL Connector, Data Aggregation, Basic LLM Chain, SMTP)
- **Generative AI:** Google Gemini API
- **BI & Visualization:** Power BI Desktop

## Key KPIs Tracked
- **Average Fill Rate %** (`Received_Qty / Order_Qty`)
- **On-Time Delivery % & OTIF %**
- **Average Delay Days** across 25 Hub + Carrier combinations
-

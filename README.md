# Ad Traffic Analysis Project

## Overview
This project analyzes ad traffic data for 6 mobile apps over a period from September 11, 2025, to September 15, 2025. The data is 
divided into 3 non-IVT (Invalid Traffic) apps and 3 IVT apps, aiming to identify patterns that explain why some apps are marked as 
IVT and others are not. The analysis uses Python with pandas and matplotlib to process and visualize the data.

## Objective
- Understand the difference between non-IVT and IVT apps based on metrics like unique_idfas, unique_ips, unique_uas, total_requests, requests_per_idfa, idfa_ip_ratio, idfa_ua_ratio, and IVT.
- Identify time-based patterns and correlations to determine why IVT occurs.
- Provide a report with insights and recommendations.

## Data Description
- *Source*: Excel Sheet with 6 sheets (App1 to App6), each containing:
  - *Total Data*: Overall summary (1 row).
  - *Daily Data*: Summary for each day (5 rows).
  - *Hourly Data*: Detailed data for each hour (approx. 60-70 rows).
- *Columns*:
  - Date: Timestamp of the data.
  - unique_idfas: Number of unique devices.
  - unique_ips: Number of unique IP addresses.
  - unique_uas: Number of unique User-Agents.
  - total_requests: Total ad requests.
  - requests_per_idfa: Requests per device.
  - impressions: Ads shown (all 0, ignored).
  - impressions_per_idfa: Impressions per device.
  - idfa_ip_ratio: Devices per IP.
  - idfa_ua_ratio: Devices per User-Agent.
  - IVT: Invalid Traffic score (0 to 1).

## Setup Instructions
1. *Install Python*: Ensure Python 3.x is installed on your system.
     pip install pandas, matplotlib

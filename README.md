# PhonePe Pulse: A Comprehensive Data Analytics Dashboard

<div align="center">

![Power BI](https://img.shields.io/badge/Power-BI-yellow?style=for-the-badge&logo=powerbi)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-blue?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-green?style=for-the-badge)
![Microsoft](https://img.shields.io/badge/Microsoft-Products-0078D4?style=for-the-badge)

*A powerful Business Intelligence dashboard for analyzing digital payment transactions*

</div>

## 📊 Project Overview

This project involves building an **End-to-End Data Analytics Dashboard** for **PhonePe**, a leading digital payments platform. The goal was to transform raw transaction data into an interactive, insightful, and visually appealing dashboard using **Microsoft Power BI**.

## 🎯 Business Objectives

- **📈 Track Performance**: Monitor total transaction volume and value across all services
- **🔍 Analyze Service Penetration**: Understand contribution of Insurance, Loans, Money Transfers, and Recharges & Bills
- **💰 Reduce Revenue Leakage**: Identify and analyze failed payments to pinpoint root causes
- **🎯 Enable Data-Driven Decisions**: Create a single source of truth for business teams

## 🛠️ Tech Stack

| Component | Technology Used |
|-----------|----------------|
| **Data Visualization** | Microsoft Power BI |
| **Data Processing** | Power Query (ETL) |
| **Dashboard Design** | Custom Visuals, Slicers, Interactive Buttons |
| **Data Modeling** | Star Schema, DAX |

## 📁 Dataset Structure

The dataset contains simulated transaction data with the following key attributes:

### User Details
- `User_ID`, `Name`, `Age`, `Join_Date`

### Transaction Information  
- `Transaction_ID`, `Amount`, `Service_Type`, `Payment_Status`, `Transaction_Date`

### Service Breakdown
- UPI payments, insurance premiums, loan types, recharge types

### Failure Analysis
- Reasons for failed payments (server errors, insufficient balance, etc.)

## 📊 Dashboard Architecture

The Power BI report consists of a **5-page interactive dashboard**:

### 🏠 **Home Page - Executive Summary**
- **Key Metrics**: Total Transaction Amount, Successful Transaction Count, Failure Rate
- **Trend Analysis**: Time-series line chart showing transaction amount over months
- **Failure Analysis**: Donut chart summarizing payment failure reasons
- **Service-wise Summary**: Card visuals for each service category
- **Global Filter**: Date range slicer for dynamic time-period analysis

### 🛡️ **Insurance Services Deep Dive**
- **Amount by Insurance Type**: Bar chart comparing Term Life, Health, Car Insurance
- **Monthly Trend**: Analysis of insurance premium payments over time
- **Payment Status Distribution**: Success vs failed transactions

### 💰 **Loan Services Analysis**
- **Loan Type Breakdown**: Personal Loans, Auto Loans, etc.
- **Disbursement Trends**: Tracking loan product uptake
- **Performance Metrics**: Success rates and volumes

### 🔄 **Money Transfer & Recharge**
- **UPI Transaction Volumes**: Money transfer analysis
- **Utility Bill Payments**: Mobile Recharge, Electricity, DTH payments
- **Service Performance**: Growth and success rates

### ❌ **Failed Payments Diagnostic**
- **Detailed Failure Analysis**: Root cause identification
- **Service-specific Patterns**: Failure trends by service type
- **Technical vs User Issues**: Categorized failure reasons
money_transfer_dominance = "50%+"
insurance_growth = "30%+ QoQ"
failure_rate = "4.2%"

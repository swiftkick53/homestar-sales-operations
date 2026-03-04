# homestar-sales-operations
End-to-end sales operations infrastructure for distributed sales teams
[README.md](https://github.com/user-attachments/files/25749816/README.md)
# Sales Operations Dashboard

A comprehensive Excel-based sales tracking and management system for a 8-person outbound sales team in the contractor acquisition space.

## Overview

This project demonstrates end-to-end sales operations infrastructure, including team performance tracking, compensation management, and real-time sales metrics. Built from scratch to scale a pilot sales operation in Canada.

**Impact**: Reduced manual reporting/analysis time by ~80% while improving data accuracy and decision-making speed.

## Problem & Solution

### The Challenge
- 9 sales reps across 3 campaign types (Subscription Winback, Acquisition Winback, Expired with Payment)
- Manual daily data entry and call sheet generation (2+ hours/day)
- Need for transparent, merit-based compensation tied to retention and acquisition
- Requirement for real-time visibility into team performance
- Territory management with varying goal structures

### The Solution
Built a modular Excel dashboard system with:
- Automated daily data ingestion from Salesforce exports
- Dynamic scoring algorithm for call prioritization
- Real-time compensation calculations
- YTD tracking and performance summaries
- Territory-specific goal settings and tracking

## System Architecture

### Core Components

#### 1. **Master Data Log**
- Central repository of all sales activity
- Dynamic SUMIFS formulas for real-time aggregation
- Linked to all downstream reports
- Structure: Date, Rep Name, Campaign Type, Outcome, Revenue, Territory

#### 2. **Daily Call Sheet Generator**
- Algorithmically prioritized list of prospects
- **Tiered Scoring System**:
  - Tier 1: High-value targets (recent engagement, high LTV)
  - Tier 2: Medium-value targets (moderate engagement history)
  - Tier 3: Standard targets (routine outreach)
- Sorted by rep assignment and territory
- Generated daily with ~15 minutes of setup time

#### 3. **Compensation Tracking**
- F98 Revenue (retention) weighted more heavily than new acquisition
- Territory-specific goal targets
- Pay period and YTD calculations
- Flexible structure allowing quick adjustments

#### 4. **Team Performance Dashboard**
- Daily/weekly/monthly summary views
- Individual rep metrics (calls, conversions, revenue)
- Campaign type breakdowns
- Territory performance comparisons

#### 5. **Gamification Elements**
- "Conversion Challenge" — weekly team competition
- Leaderboards by campaign type
- Streak tracking and visual feedback

## Key Features

### Data Automation
```
Salesforce Export → Data Import Sheet → Master Log → Daily Reports
```

- One-click daily data refresh
- Validation checks to prevent data quality issues
- Automated calculations across all dependent sheets

### Flexible Territory Management
- Territory-specific goal settings
- Dynamic goal weighting (can adjust retention vs. acquisition focus)
- Territory assignment tracking per rep

### Real-Time Visibility
- Updated metrics refresh automatically from master log
- No manual dashboard updates needed
- Compensation calculations update in real-time

### Compensation System
- **Retention Focus**: F98 revenue weighted to incentivize customer retention
- **Territory Variation**: Different goal targets based on territory maturity
- **Transparency**: Every rep can see exactly how compensation is calculated

## How to Use

### Daily Workflow
1. Export Salesforce data (Activities, Opportunities, Accounts)
2. Paste into "Data Import" sheet
3. Validation checks automatically run
4. Master log updates automatically
5. Daily call sheet and metrics regenerate
6. Distribute call sheet to reps

### Weekly Tasks
- Review team dashboard for performance trends
- Adjust priority tiers if needed based on results
- Check compensation tracking for accuracy

### Monthly Tasks
- Generate YTD summary report
- Review territory performance
- Assess campaign type effectiveness
- Plan adjustments for next month

## Technical Details

### Excel Formulas Used
- **SUMIFS**: Aggregating metrics across multiple dimensions
- **INDEX/MATCH**: Dynamic lookups and territory assignments
- **COUNTIFS**: Conversion rate calculations
- **Data Validation**: Dropdown menus for consistent data entry
- **Conditional Formatting**: Visual performance indicators

### Data Structure
All data normalized around:
- Rep Name
- Territory
- Campaign Type
- Date
- Outcome (Connected, Qualified, Converted, etc.)
- Revenue Amount

### Scalability
System designed to handle:
- Up to 15-20 sales reps without performance degradation
- Multiple campaign types and territories
- Historical data aggregation (12+ months)
- Custom goal structures per territory

## Results & Metrics

### Time Savings
- **Before**: 2-2.5 hours/day manual data entry and call sheet creation
- **After**: ~15 minutes/day setup + automated generation
- **Savings**: ~1.75 hours/day × 5 days/week = 8.75 hours/week (20% of a full-time resource)

### Data Quality
- 100% data validation before entering master log
- Real-time visibility catches errors immediately
- Audit trail of all changes via Salesforce exports

### Team Impact
- Transparent, merit-based compensation increased buy-in
- Leaderboards and gamification improved engagement
- Clear daily priorities reduced decision fatigue

## Files Included

- `Master_Sales_Log.xlsx` — Central data repository
- `Daily_Call_Sheet_Generator.xlsx` — Automated call prioritization
- `Compensation_Tracker.xlsx` — Real-time compensation calculations
- `Team_Dashboard.xlsx` — Performance metrics and summaries
- `Territory_Goals.xlsx` — Territory management and target setting
- `Documentation.md` — Full system documentation and formulas

## Future Enhancements

### Python Migration
- Automate Salesforce API data exports
- Build call sheet generator in pandas (faster, more flexible)
- Generate reports as PDF or email automatically
- Database backend instead of Excel for scalability

### Advanced Analytics
- Predictive scoring based on historical conversion rates
- Opportunity pipeline forecasting
- Campaign performance attribution

### Integration
- Zapier workflows for real-time data ingestion
- HubSpot integration for enhanced lead tracking
- Slack notifications for daily metrics

## Lessons Learned

1. **Tiered Scoring**: Simple 3-tier system beats complex algorithms — easy for reps to understand and trust
2. **Retention Focus**: Weighting retention more heavily than acquisition changed team behavior positively
3. **Transparency**: When reps can see the exact calculation of their compensation, it builds trust
4. **Gamification**: Friendly competition (not cutthroat) increases engagement without toxicity

## Contact & Questions

Questions about this approach? Reach out at jandrewsindy@gmail.com — happy to discuss compensation design, call prioritization algorithms, or sales infrastructure philosophy.

---

**Built with**: Excel, Google Sheets, Salesforce
**Skills Demonstrated**: Sales Operations, Data Design, Process Automation, Compensation Planning, Team Leadership

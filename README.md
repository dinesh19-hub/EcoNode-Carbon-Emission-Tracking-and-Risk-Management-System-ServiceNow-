
# 🌍 EcoNode — Carbon Emission Tracking & Risk Management System

> Enterprise supply chain carbon operations control tower built on **ServiceNow Australia Release**

![Platform](https://img.shields.io/badge/Platform-ServiceNow-success)
![Release](https://img.shields.io/badge/Release-Australia-blue)
![Language](https://img.shields.io/badge/Language-JavaScript-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Overview

EcoNode is a ServiceNow-based supply chain transparency and carbon operations platform that helps organizations log supplier emission data, calculate CO₂e automatically, classify supplier risk, trigger remediation workflows, and visualize high-risk vendors on a geospatial dashboard.

The project replaces disconnected spreadsheets with a fully automated workflow using:

- Service Portal for data capture
- Scripted REST APIs for carbon calculation
- Flow Designer for automation
- Business Rules for audit trail triggering
- Scheduled Jobs for recurring supplier risk calculation
- UI Builder + Platform Analytics for dashboard visibility

The implementation guide documents the full build in the **Australia release** of ServiceNow PDI and is designed to be demo-safe and production-style in architecture. :contentReference[oaicite:0]{index=0} :contentReference[oaicite:1]{index=1}

---

## 🎯 Problem Statement

Many supply chain teams still track vendor carbon emissions in spreadsheets. That creates delays, manual errors, weak auditability, and poor visibility into supplier risk.

EcoNode solves this by:

- capturing emissions through a Service Portal
- calculating footprint values automatically
- updating supplier risk in real time
- creating remediation tasks for breaches
- recording history for audit and compliance
- showing the whole picture in one dashboard

---

## 🧱 What This Project Contains

EcoNode is built in phases, starting from initial PDI setup and ending with testing, demo preparation, and career assets. The guide explicitly structures the solution into phases from **0 to 12**, covering setup, app creation, database tables, portal form, REST integration, Flow Designer automation, risk engine, dashboard, testing, demo script, troubleshooting, checklist, and resume/interview material. :contentReference[oaicite:2]{index=2}

---

## 🛠️ Tech Stack

- ServiceNow Australia Release
- App Engine Studio / Studio
- Service Portal
- Scripted REST API
- REST Message
- Flow Designer
- Business Rules
- Scheduled Jobs
- GlideRecord
- GlideAggregate
- UI Builder
- Platform Analytics
- JavaScript

---

# 🔄 Phase-by-Phase Implementation

## Phase 0 — Initial Setup

The first step is requesting a ServiceNow Personal Developer Instance and selecting **Australia** in the release dropdown. After login, the guide recommends enabling the application picker and update set picker so you always know which scope you are working in. It also stresses verifying that the build name really shows Australia in system diagnostics. :contentReference[oaicite:3]{index=3}

### What is carried out here
- create ServiceNow developer account
- request PDI
- select Australia release
- log in as admin
- enable scope visibility in header
- confirm release version in stats

### Why it matters
This avoids building in the wrong release and prevents scope mistakes later in the project. :contentReference[oaicite:4]{index=4}

---

## Phase 1 — Create Application

A scoped application named **EcoNode** is created in Studio. The system generates a scope prefix like `x_12345_econode`, and that scope is used in every table, script, flow, and business rule. Two roles are created: `econode_user` and `econode_admin`, and both are assigned to the admin user. :contentReference[oaicite:5]{index=5}

### What is carried out here
- create scoped app in Studio
- create roles
- assign roles to admin user
- keep all work inside the EcoNode scope

### Why it matters
Scoped development keeps the project isolated from global ServiceNow records and makes the app cleaner and safer to manage. :contentReference[oaicite:6]{index=6}

---

## Phase 2 — Create Database Tables

Four core tables are created.

### 1) Supplier
This table extends `Company` and stores supplier metadata, geolocation, and risk fields. Latitude and longitude must be **Decimal**, not String, because GeoMap visualization will not work otherwise. The guide explicitly warns that String coordinates will produce a blank map. 

### 2) Emission Log
This table stores the raw emission submissions. It includes:
- Supplier reference
- Activity type
- Amount
- Calculated CO₂e

The guide warns that the generated column name for `Calculated CO2e` must be checked in Dictionary because it may appear as either `calculated_co2e` or `calculated_co2_e` depending on the instance. That exact name is later required in scripts. 

### 3) Remediation Task
This table extends `Task`, giving it built-in task behavior such as assignment and state. It stores supplier reference and violation reason. :contentReference[oaicite:9]{index=9}

### 4) Risk History
This table stores supplier reference, recorded date, and daily risk score so the platform can preserve audit history over time. :contentReference[oaicite:10]{index=10}

### What is carried out here
- build supplier master table
- create emission logging table
- create remediation task table
- create audit/history table
- validate field types, especially decimal coordinates and CO₂e field names

---

## Phase 3 — Service Portal Input Form

A Record Producer named **Log Environmental Data** is created on the Emission Log table. It contains mapped variables for Supplier, Activity Type, and Usage Amount. The guide emphasizes checking **Map to field** for each variable so the submitted portal data actually lands in the backend table. :contentReference[oaicite:11]{index=11}

### What is carried out here
- create Record Producer
- map supplier selection to Supplier reference
- map activity type to choice field
- map amount to numeric field
- test via “Try It”
- confirm emission log record is created

### Why it matters
This gives the platform a front-end data entry point for vendors or compliance teams instead of manually entering backend records. :contentReference[oaicite:12]{index=12}

---

## Phase 4 — REST Integration

This phase uses a two-part REST setup.

### Part A: Mock Scripted REST API
A Scripted REST API named **EcoNode Carbon Mock** is created with a `calculate` POST resource. It accepts activity type and amount, uses a multiplier, and returns JSON containing the calculated CO₂e. Authentication is turned off for demo stability. :contentReference[oaicite:13]{index=13}

### Part B: Outbound REST Message
A REST Message named **Carbon Calculator API** is configured to call the mock endpoint. The `Content-Type: application/json` header must be placed on the **Default POST** method, not on the parent record. The body uses substitution variables for activity type and amount, and the message is tested to confirm the response. 

### What is carried out here
- create inbound mock carbon calculation API
- test response using sample JSON
- copy full endpoint URL
- create outbound REST Message
- set headers correctly
- test request/response flow

### Why it matters
This gives EcoNode a stable integration layer without relying on external services during demo or development. :contentReference[oaicite:15]{index=15}

---

## Phase 5 — Flow Designer Automation

This phase creates the automation pipeline.

### Flow 1: Carbon Calculation
A custom action **Parse CO2e JSON** is built because Flow Designer cannot natively parse the returned JSON string in this setup. Then Flow 1 is created to trigger on Emission Log record creation, call the REST Step, parse the response, and update the record with calculated CO₂e. In Australia, the action is specifically called **REST Step** under ServiceNow Core. 

### Flow 2: Risk Response
Flow 2 triggers when the CO₂e field **changes** and is **greater than 1000**. That dual condition prevents duplicate remediation tasks. It then creates a Remediation Task and updates the supplier risk status to high. 

### Flow 3: Audit Trail
Flow 3 creates a Risk History record when Supplier risk score changes. The guide notes that relying only on a Flow trigger from a scheduled update is not reliable, so a Business Rule is used to call FlowAPI directly. That is the stable way to launch the flow after the scheduled job updates supplier records. 

### What is carried out here
- build custom JSON parsing action
- create automatic carbon-calculation flow
- create breach-response flow with duplicate-safe trigger
- create audit-trail flow
- use Business Rule + FlowAPI for reliable Flow 3 execution

---

## Phase 6 — Scripting: Risk Engine

A scheduled job named **Calculate Supplier Risk Status** runs daily. It loops through suppliers, uses `GlideAggregate` to compute average CO₂e, and classifies risk as low, medium, or high based on thresholds. The guide stresses verifying the exact CO₂e column name in Dictionary first, because the wrong column name can silently break the aggregate logic. It also includes fallback handling for suppliers with no logs, resetting them to low risk instead of leaving stale high values. 

### Risk thresholds used
- below 250 → low
- 250 to 800 → medium
- above 800 → high :contentReference[oaicite:20]{index=20}

### What is carried out here
- verify dictionary column name
- create scheduled job
- calculate average supplier emissions
- update supplier risk score
- prevent stale status
- log success message

### Why it matters
This is the long-running risk engine that keeps supplier status accurate even when no new submission is happening. 

---

## Phase 7 — UI Builder Dashboard

The dashboard is created in UI Builder as **EcoNode Control Tower** with a 2-column page layout. Before the dashboard works properly, test suppliers are updated with latitude and longitude values. A GeoMap visualization is built from the Supplier table, and chart colors are configured so `low`, `medium`, and `high` map to green, amber, and red respectively. The dashboard then places the GeoMap at the top and list components for high-risk suppliers and open remediation tasks below. 

### What is carried out here
- add test geographic coordinates
- create GeoMap visualization
- map latitude, longitude, label, and risk status
- define pin colors
- create UI Builder experience
- build dashboard page
- add map and risk/task lists

### Why it matters
This is the executive-facing view of the project. It turns backend automation into a visible control tower. :contentReference[oaicite:23]{index=23}

---

## Phase 8 — End-to-End Testing

The portal is tested by submitting a Freight entry with Amount = 2000. The expected result is:
- Emission Log record created
- Flow 1 completes
- CO₂e becomes 5000
- Flow 2 triggers
- Remediation Task is created
- Supplier Risk Status becomes High
- Risk History record is created
- Dashboard pin turns red

The guide also lists troubleshooting checks for 401, 404, null JSON parsing, and missing field errors. :contentReference[oaicite:24]{index=24}

### What is carried out here
- submit test portal data
- validate calculation
- confirm flows executed
- verify breach handling
- confirm audit trail
- inspect dashboard result

### Why it matters
This proves the whole chain works from front-end entry to risk classification and UI reflection. :contentReference[oaicite:25]{index=25}

---

## Phase 9 — Demo Preparation

A demo script is provided with four screens:
1. Dashboard opening
2. Service Portal submission
3. Flow Designer execution
4. Dashboard refresh showing the wow moment

The script explains how a high-emission submission causes the map pin to turn red, a remediation task to appear, and a risk history entry to be logged. The guide also includes a backup plan: if the map fails, show the supplier list and remediation tasks instead. 

### What is carried out here
- prepare walkthrough
- rehearse story flow
- demonstrate automation impact
- keep backup view ready for demo day

---

## Phase 10 — Common Errors & Fixes

The guide documents practical failure modes such as:
- flow not activated
- REST 401 unauthorized
- REST 404 due to missing `/calculate`
- empty CO₂e after parsing
- duplicate remediation tasks
- blank GeoMap due to String coordinates
- wrong chart colors
- silent scheduled script failures
- missing Map to field settings
- cross-scope privilege issues

This section is useful both for debugging and for interview discussion because it shows how the platform was stabilized during implementation. :contentReference[oaicite:27]{index=27}

---

## Phase 11 — Final Checklist

The final checklist confirms every major component before demo:
- Australia PDI confirmed
- all four tables created
- decimal coordinates validated
- mock API returns 200
- REST message test passes
- custom action published
- Flow 1 active
- Flow 2 uses dual condition
- Flow 3 and its Business Rule are active
- scheduled job completes successfully
- end-to-end test passes
- dashboard loads correctly
- demo run-through completed twice :contentReference[oaicite:28]{index=28}

---

## Phase 12 — Bonus: Career Assets

The guide includes ATS-friendly resume bullets, interview Q&A, and a 90-second elevator pitch. It highlights the architectural decisions behind JSON parsing, GlideAggregate, mock REST APIs, Business Rule-triggered FlowAPI, and the UI Builder geospatial dashboard. :contentReference[oaicite:29]{index=29}

---

# 🔑 Key Features

- Service Portal-based emissions capture
- Scripted REST API carbon calculator
- Outbound REST Message integration
- Flow Designer automation
- Duplicate-safe remediation trigger
- Scheduled supplier risk scoring
- Business Rule-triggered FlowAPI audit trail
- Risk History logging
- GeoMap dashboard
- Red/amber/green supplier visualization

---

# 🧠 Architecture Summary

```text
Supplier submits emission data
        ↓
Record Producer
        ↓
Emission Log created
        ↓
Flow 1 calls REST Step
        ↓
Mock API calculates CO₂e
        ↓
Emission record updated
        ↓
Flow 2 checks breach threshold
        ↓
Remediation Task created
        ↓
Supplier risk updated
        ↓
Scheduled Job recalculates averages
        ↓
Business Rule triggers Flow 3
        ↓
Risk History record created
        ↓
UI Builder dashboard reflects status
```

---

# 📈 Risk Logic

The supplier risk engine continuously evaluates the average CO₂e emissions recorded for each supplier. Using a scheduled job powered by **GlideAggregate**, EcoNode calculates the average emission score and automatically classifies suppliers into predefined risk categories.

| Average CO₂e | Risk Status | Action |
|--------------|------------|--------|
| **< 250** | 🟢 Low | Supplier is compliant. No remediation required. |
| **250 – 800** | 🟡 Medium | Supplier requires monitoring and periodic review. |
| **> 800** | 🔴 High | Supplier is flagged as high risk and an automated remediation workflow is initiated. |

When a supplier exceeds the configured threshold, EcoNode automatically:

- Updates the supplier's **Risk Status**
- Creates a **Remediation Task**
- Records the event in **Risk History**
- Refreshes the **UI Builder Dashboard**
- Highlights the supplier on the **GeoMap** using a red indicator

---

# 🧪 End-to-End Demo Flow

The following sequence demonstrates the complete automation pipeline within EcoNode.

```text
1. Open the EcoNode Control Tower Dashboard

                │
                ▼

2. Navigate to the Service Portal

                │
                ▼

3. Submit Environmental Data

   Supplier       : Test Supplier
   Activity Type  : Freight
   Amount         : 2000

                │
                ▼

4. Record Producer creates an Emission Log record

                │
                ▼

5. Flow Designer automatically triggers

                │
                ▼

6. Scripted REST API calculates CO₂e

        2000 × 2.5 = 5000 CO₂e

                │
                ▼

7. Emission Log is updated with the calculated value

                │
                ▼

8. Risk Assessment Engine evaluates supplier risk

                │
                ▼

9. Supplier exceeds threshold (>1000)

                │
                ▼

10. Automated actions executed

✓ Supplier Risk Status updated to HIGH
✓ Remediation Task created
✓ Risk History record inserted
✓ Dashboard refreshed
✓ GeoMap pin changes from Green to Red

                │
                ▼

11. Compliance team can immediately identify and respond to the high-risk supplier.
```

---

# 👤 Author

**Dinesh Konda**

**Bachelor of Technology (B.Tech) – Computer Science and Engineering**

**SRM Institute of Science and Technology**

**ServiceNow Certified System Administrator (CSA)**

**ServiceNow Certified Application Developer (CAD)**

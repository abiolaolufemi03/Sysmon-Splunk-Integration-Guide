# Sysmon-Splunk-Integration-Guide
A step-by-step guide for installing and configuring **Sysmon** on Windows, collecting logs, and ingesting them into **Splunk Enterprise** for monitoring and analysis.



## Overview

This repository documents the process of:
- Installing Sysmon with a custom configuration
- Verifying Sysmon logs in Windows Event Viewer
- Configuring Splunk to collect Sysmon Operational logs
- Uploading sample/exported data (CSV) to Splunk
- Searching and visualizing Sysmon events in Splunk

## Prerequisites

- Windows machine (tested on recent versions)
- Splunk Enterprise installed and running
- Administrative privileges

## Step 1: Install Sysmon

Download Sysmon from Microsoft Sysinternals and the official Splunk Add-on.

![Sysmon Installed](images/sysmon-installed.png)

**Cmd Installation Command:**
sysmon64.exe -accepteula -i sysmonconfig.xml

Step 2: Verify Logs in Event Viewer
Open Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

You should see events like Process Create, File Create, Image Loaded, etc.
Step 3: Configure Splunk Event Log Collection


Go to Settings → Data Inputs → Event Log Collections
Ensure Sysmon/Operational is included in the localhost collection


Step 4: Download Splunk Add-on for Sysmon
Get the official add-on from Splunkbase for better field extraction and CIM compliance.


Step 5: Add Sample Data to Splunk
Export Sysmon events to CSV and upload via Add Data wizard.


Step 6: Search in Splunk
Example search for Sysmon events:
splsource="SplunkEx.csv" host="labuser1" index="splunkex1" sourcetype="csv"
<img src="images/splunk-search.png" alt="Splunk Search Results">

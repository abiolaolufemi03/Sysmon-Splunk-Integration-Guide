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

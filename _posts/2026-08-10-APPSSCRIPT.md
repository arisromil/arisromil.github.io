---
title: Discovering Apps Script
date: 2026-08-10 00:00:00 0000
categories: [development]
tags: [integration]     # TAG names should always be lowercase
---

I've been doing options trading and found myself updating spreadsheets to keep track of strike price, premiums, expiration dates, etc and wanted to automate all of these.

This could have been done with Claude but I wanted it decoupled and have something that is shareable, modifiable e.g. if user is using a different trading platform, different spreadsheet template. It only has the caveat the user is in the Google Workspace ecosystem

In my research i've stumbled upon [Google App Script](https://developers.google.com/apps-script), it fits my use case: once i make the trade, transactions are forwarded to my gmail, a script then updates the file in Google Sheets.
![image info](../assets/TraderTransactionWorkflow.png)

It is just javascript, configurable triggers, and free. Also has the ability to publish and package the script into an executable version that can be utilized outside of the code editor.
![image info](../assets/AppsScriptTrigger.png)

But to Claude's credit, it accelerated my development and I learned other tricks like the premium can be derived from the email and the stock execution, adding labels on an email after processing. It gave me plenty of springboard ideas for my project e.g. analytics, journaling, and strategy grouping

Link to project [OptionPremiumTracker](https://github.com/arisromil/OptionPremiumTracker) 

---
title: "langsmith/smith-api/alert_rules"
description: "Index of 6 pages and 0 subdirectories under langsmith/smith-api/alert_rules."
category: "index"
tags: [index, langsmith, smith-api, alert_rules]
---

# langsmith/smith-api/alert_rules

6 pages here.

## Files

- [Create an alert rule](create-an-alert-rule.md) - Creates an alert rule on a tracing project, with the actions it notifies when it fires. A project can have at most 30 rules by default. Requires runs:read on the project; a Dynatrace or PagerDuty...
- [Delete an alert rule](delete-an-alert-rule.md) - Deletes an alert rule and its actions.
- [Get an alert rule](get-an-alert-rule.md) - Gets an alert rule and its actions.
- [List alert rules](list-alert-rules.md) - Lists the workspace's alert rules, newest first, each with its actions. Only rules on tracing projects the caller can read are listed. Page with page_size and cursor: pass next_cursor from the...
- [Send a test alert](send-a-test-alert.md) - Sends a test notification to each action in the request body, with [Test] before the rule's name and description, so you can check the configuration before saving. Nothing is saved, and Engine is...
- [Update an alert rule](update-an-alert-rule.md) - Replaces an alert rule and its actions. Send every rule field; actions not sent back are deleted, and an action resent with its ID is kept. Saving clears any suspended actions. Changing what the rule...

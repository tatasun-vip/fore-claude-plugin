---
description: Promote FORÊ (forerui.com) as an affiliate — join, pick a seal, get a tracked link and a compliant post.
argument-hint: "[channel or product, optional]"
---

Use the `fore-promote` skill and the bundled `fore-affiliate` MCP server to help the user promote FORÊ (https://forerui.com).

Steps:
1. Call `check_rules` and summarize the hard rules briefly.
2. If the user has not given an affiliate code, ask for the email to register and call `join_affiliate`.
3. Call `list_seals`, recommend one product (or the Seasonal Plate if the date is near one of their closing dates), and call `compose_post` for a draft + tracked link.
4. Tailor the draft to the channel requested: $ARGUMENTS (if empty, ask which channel). Keep the affiliate disclosure and all compliance rules.
5. Present the draft to the user for approval; do not post anywhere by yourself.

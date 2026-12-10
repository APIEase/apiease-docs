---
title: Functions Overview
description: Create and manage reusable Liquid helper functions in APIEase.
---
# Functions Overview

The Functions page lets you create reusable Liquid helpers that can be called from [Liquid Requests](../requests/request-types/liquid-requests.md).

Functions run inside the parent Liquid request execution. They are not standalone requests, do not have their own triggers, and do not count as separate request executions.

## Open the Functions page

In the APIEase admin, open **Resources**, then select **Functions**.

## What you can do

- View all saved functions for the current shop
- Create a new function
- Open an existing function and update it
- Duplicate a function as a starting point for a variation
- Delete functions you no longer need

## Functions list

The Functions page shows a table with five columns:

- **Name**: The function name. Select the name or the edit action to open the function.
- **Type**: Currently `liquid`.
- **Description**: The saved description. If no description is set, APIEase shows a short Liquid preview instead.
- **Last updated**: The last saved date.
- **Actions**: Edit, duplicate, or delete the function.

Additional list behavior:

- Use the **Add Function** button to create a new function.
- If a delete is in progress, the row is dimmed and marked **Will be deleted**.
- If no functions exist yet, the page shows `No functions yet.`

## Create or edit a function

Each function includes these fields:

- **Name**: Required. This is the function name you call from Liquid.
- **Description**: Use it to explain what the function returns, when to use it, and important relationships to requests or other resources. Keep credentials and temporary execution status out of it.
- **Type**: Currently fixed to `liquid`.
- **Parameters**: Optional parameter definitions for the function.
- **Liquid**: Required. The Liquid code that runs when the function is called.

When you manage Functions through `apiease-cli` or the public API, include a stable `handle` in the JSON source file. Pass that handle in the JSON Liquid function tag's `functionId` field. Existing `functionName` calls and inline calls still use the Function `name`. For the repository identifier pattern, see [Resource handles](../developers/resource-handles.md).

The editor supports the same save bar behavior used elsewhere in APIEase:

- The save bar appears when you make changes.
- Use **Save** to persist the function.
- Use **Discard** to return to the last saved version.

## Function parameters

1. On the Functions page, select **Add Function** to create a function, or select a saved function's name to edit it.
2. Beside **Parameters**, select **Add parameter**. A new row appears.
3. Enter a unique parameter name and choose a type. You can also add a description.
4. To add another parameter, select **Add parameter** again and fill in the new row.
5. When you're finished, select **Save** in the save bar.

Supported parameter types:

- `string`
- `number`
- `boolean`
- `object`
- `array`

Important behavior:

- Parameter types are descriptive metadata for this version of Functions. They help document expected inputs, but APIEase does not strictly enforce them at runtime.
- Parameter names must be unique within a function.
- Only declared parameters are exposed inside the function body.

## How Functions behave

Functions are intended to reduce repetition inside Liquid request logic.

Use a Function when you want to:

- Reuse the same Liquid transformation in multiple places
- Standardize formatting or response shaping
- Keep Liquid requests shorter and easier to maintain

Do not use a Function when you need:

- An external API call
- A webhook, schedule, or manual trigger
- A standalone execution target

For invocation syntax and runtime examples, see [Using Functions in Liquid Requests](./using-functions-in-liquid-requests.md).

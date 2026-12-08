---
title: Window Function
published: 2026-12-07T00:00:00.000Z
---
A SQL window function is a function that defines a window of rows related to the current row and computes a value across that window for each row, while keeping all individual rows in the result set


One type of window function is LEAD().

LEAD is a SQL Server window function where we get the next value by using the current value  as a cursor. It looks up a fixed offset inside a sorted partition based on a row order we define. 

We can build new columns that looks like a linked list, but is a positional offset lookup not a pointer structure. 

`LEAD(expr, offset, default)`


![](../images/lead_partition_by_en.gif)

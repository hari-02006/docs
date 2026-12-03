---
Title: '.expandtabs()'
Description: 'Replaces tabs in a Python string with spaces based on the position of each tab.'
Subjects:
  - 'Computer Science'
  - 'Code Foundations'
Tags:
  - 'Methods'
  - 'Strings'
CatalogContent:
  - 'learn-python-3'
  - 'paths/computer-science'
---

Python's **`.expandtabs()`** method returns a string with each tab character (`\t`) replaced by spaces. The number of spaces depends on the tab's position in the line.

## Syntax

```pseudo
text.expandtabs(tabsize=8)
```

- `text` is the string containing the tabs.
- `tabsize` is an optional integer that sets the number of character positions between tab stops. The default is `8`.

For a positive `tabsize`, each tab adds enough spaces to reach the next tab stop. A newline (`\n`) or carriage return (`\r`) restarts the count from zero. A `tabsize` of `0` or less removes all tabs.

## Example

The following example compares the default spacing with tab stops six positions apart.

```py
heading = 'Name\tScore'

print(heading.expandtabs())
print(heading.expandtabs(tabsize=6))
```

The first call adds four spaces after `Name`. The second call adds two.

```shell
Name    Score
Name  Score
```

## Codebyte Example

This example aligns the scores in a short table by using the same tab stops on each line.

```codebyte/python
score_table = 'Name\tScore\nMaya\t92\nLeo\t87'

print(score_table.expandtabs(6))
```

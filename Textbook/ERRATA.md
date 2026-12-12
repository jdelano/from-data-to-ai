# Textbook errata

These corrections apply to the linked [e-book PDF](From%20Data%20to%20AI%20%28ebook%29.pdf). Page numbers refer to the printed page numbers shown in the book.

## Chapter 6, page 155: Boolean operations in Listing 6.3

Only Alice (row 0) satisfies both conditions. Diana (row 3) has an age in the accepted range, but her GPA is 1.9, so she does not meet the requirement of a GPA above 3.5. Charlie meets the GPA condition but not the age condition.

The [listing](../Chapter06/Listing6-3.py) is correct as written. Evaluating `normal_high_achievers.tolist()` gives `[True, False, False, False, False]`.

## Chapter 8, page 231: Caption for Listing 8.15

The caption should say **Converting Long to Wide with `pivot()`**. The [listing](../Chapter08/Listing8-15.py) starts with one row per student and test type and produces separate columns for `final`, `midterm`, and `project`.

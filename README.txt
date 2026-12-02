Restaurant Billing Counters - Java practical

Use this exact package capitalization in all files:
  Kitchen.model
  Kitchen.app


Open PowerShell in the src folder and run:
  javac Kitchen/model/*.java Kitchen/app/Main.java
  java Kitchen.app.Main

Expected summary:
---- Day summary ----
Dine-in: 3 bill(s), 1 rejected, Rs. 760
Online: 3 bill(s), 1 rejected, Rs. 820
Total bills: 6
Rejected: 2
Day total: Rs. 1580

Note: The individual bill lines may appear in a different order because the counters run concurrently.

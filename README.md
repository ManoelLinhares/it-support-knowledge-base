# Print queue stuck / documents won't print

## Symptoms
Documents stay "in queue" and nothing prints.

## Cause
Corrupted print jobs block the Print Spooler service.

## Solution
1. Open services.msc
2. Stop "Print Spooler"
3. Delete files in C:\Windows\System32\spool\PRINTERS
4. Start "Print Spooler" again

## How to verify
Print a test page.

## Prevention
...

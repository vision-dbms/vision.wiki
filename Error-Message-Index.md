# [[Cartesian Space Exceeded|cartesian-space-exceeded-errors]]

From `TomorrowsEmergency.vis`:

```
--> Running out of Cartesian Space For:
[ 77:    842]  Time Series                  176,909,428
   Rows:                                      1,128,715
   Columns:                                       1,901
   Elements:                                 37,058,058
   Indexing Type: Product Mapped
   Cartesian Space Size:                  2,145,687,215
   Percent Full:                                      2%
   -- If converted to Partition Mapped: 
      Map Size:                             148,232,272
   Map Size:                                 19,618,564
```

## Other symptomatic error messages

```
***** 21F81870.85AF4426.00000000 Tue Oct  6 04:14:38 2015 vadmin [10148 10148 1067 1067]
>>>  Error Log Entry[1]  <<<
*    Positional Token Representation Type Handler [1418]
*    An Internal Inconsistency
*    _AppendAdjustment: Instruction Out of Bounds
*        Origin:2146621926, Shift:2040846, ElementCount:2146621926
```

```
***** 21F80E78.85AF4426.00000000 Tue Oct  6 06:45:13 2015 vadmin [10148 10148 1067 1067]
>>>  Error Log Entry[1]  <<<
*    Link Representation Type Handler [669]
*    An Internal Inconsistency
*    rtLINK_Append: Reference Out of Order: O=-2147483177, RL=2147482216
```

More information about [[Cartesian Space Exceeded problems|cartesian-space-exceeded-errors]]
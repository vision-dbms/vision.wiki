## Build a reproducer

First, to reproduce the error, we had to find the `limit datasize` from the job that malloc-ed and then run it in a session connected to the appropriate version of the database.

It is important to note the run against an old version of the database because the update had subsequently completed; building new holdings takes more memory than overwriting holdings already in the database. It will also take at least some memory to profile the database.

```
% limit datasize 4000000
% batchvision -v 5099805
V> 20091016 evaluate: [ IVR Holdings doitFor: 20091016 asDate; ];
V> ?G
** MALLOC
% limit datasize 5000000
% batchvision -v 5099805
V> 20091016 evaluate: [ IVR Holdings doitFor: 20091016 asDate; ];
V> ?G
V> "starting investigation" printNL;
```

## Run your reproducer in a "bigger" session 

Then you can see above that you simply bump the `limit datasize` in another session with your reproducer.  This results in a running session where you can look at the structures that your update has modified!

## Survey the big structures

This query quickly shows you how much memory the big containers are using:

```
^tmp define: 'bigContainerCount' toBe: 10;

!bigContainers <- AdminTools objectSpaceList
  extendBy: [ !bc; !os <- ^self; ] .
  iterate: [
    :bc <- os containerList
      select: [ (containerAddrType > 0) ] .
      sortDown: [ containerSize ] .
      first: ^tmp bigContainerCount ;
  ] .
  collectListElementsFrom: [ bc ] .
  reject: [ containerSize isNA ] . # optional but usually helpful
  sortDown: [ containerSize ] .
  first: ^tmp bigContainerCount;

bigContainers do: [
    displayContainerInfo;
  ] .
  total: [ containerSize ] . printWithCommasNL: 20;
```

_**TIP:** In large databases you may want to do this query only on the object spaces that you know are impacted by the load.  Iterating through each object spaces containerList can take a very long time and use memory in a session that won't be reclaimed_

# Memory Usage Nuances

## Container Table Traversal

Container Table traversal uses up memory that can't be reclaimed by a session.  This query demonstrates this phenomenon effectively:

```
"Before:" printNL;
AdminTools displayMemoryStats;

AdminTools objectSpaceList iterate: [ containerList ];

newLine print;
"After Traversal:" printNL;
AdminTools displayMemoryStats;

Utility collectSessionGarbage;

newLine print;
"After collectSessionGarbage:" printNL;
AdminTools displayMemoryStats;
```

You can see that the 83MB used by the traversal can't be reclaimed by a `collectSessionGarbage`:
```
Before:
  Current allocation level:          2,645,104
  Session maximum:                   2,663,384
  Heap limit:                    2,684,354,560
  Total size of mapped segments     18,833,024

After Traversal:
  Current allocation level:         83,310,008
  Session maximum:                 118,069,376
  Heap limit:                    2,684,354,560
  Total size of mapped segments683,359,575,500

After collectSessionGarbage:
  Current allocation level:         83,312,008
  Session maximum:                 118,071,376
  Heap limit:                    2,684,354,560
  Total size of mapped segments683,359,575,500
```

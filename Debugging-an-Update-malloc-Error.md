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


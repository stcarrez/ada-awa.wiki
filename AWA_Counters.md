# awa-counters --

## Introduction
The <b>Counters</b> module defines a general purpose counter service that allows to
associate counters to database entities.  For example it can be used to track the number
of times a blog post or a wiki page is accessed.  The <b>Counters</b> module maintains the
counters in a table on a per-day and per-entity basis.  It allows to update the full counter
in the target database entity table.

## Counter Module
The <tt>Counter_Module</tt> manages the counters associated with database entities.
To avoid having to update the database each time a counter is incremented, counters
are kept temporarily in a <tt>Counter_Table</tt> protected type.  The table contains
only the partial increments and not the real counter values.  Counters are flushed
when the table reaches some limit, or, when the table is oldest than some limit.
Counters are associated with a day so that it becomes possible to gather per-day counters.
The table is also flushed when a counter is incremented in a different day.

### Integration
An instance of the <tt>Counter_Module</tt> must be declared and registered in the
AWA application.  The module instance can be defined as follows:

```
with AWA.Counters.Modules;
...
type Application is new AWA.Applications.Application with record
   Counter_Module : aliased AWA.Counters.Modules.Counter_Module;
end record;
```

And registered in the `Initialize_Modules` procedure by using:

```
Register (App    => App.Self.all'Access,
          Name   => AWA.Counters.Modules.NAME,
          Module => App.Counter_Module'Access);
```

### Counter Declaration
Each counter must be declared by instantiating the <b>Definition</b> package.
This instantiation serves as identification of the counter and it defines the database
table as well as the column in that table that will hold the total counter.  The following
definition is used for the read counter of a wiki page.  The wiki page table contains a
<i>read_count</i> column and it will be incremented each time the counter is incremented.

```
 with AWA.Counters.Definition;
 ...
 package Read_Counter is
    new AWA.Counters.Definition (AWA.Wikis.Models.WIKI_PAGE_TABLE, "read_count");
```

When the database table does not contain any counter column, the column field name is not
given and the counter definition is defined as follows:

```
 with AWA.Counters.Definition;
 ...
 package Login_Counter is
    new AWA.Counters.Definition (AWA.Users.Models.USER_PAGE_TABLE);
```

Sometimes a counter is not associated with any database entity.  Such counters are global
and they are assigned a unique name.

```
 with AWA.Counters.Definition;
 ...
 package Start_Counter is
    new AWA.Counters.Definition (null, "startup_counter");
```

### Incrementing the counter
Incrementing the counter is done by calling the <b>Increment</b> operation.
When the counter is associated with a database entity, the entity primary key must be given.
The counter is not immediately incremented in the database so that several calls to the
<b>Increment</b> operation will not trigger a database update.

```
 with AWA.Counters;
 ...
 AWA.Counters.Increment (Counter => Read_Counter.Counter, Key => Id);
```

A global counter is also incremented by using the <b>Increment</b> operation.

```
 with AWA.Counters;
 ...
 AWA.Counters.Increment (Counter => Start_Counter.Counter);
```

## Counter Bean
The <b>Counter_Bean</b> allows to represent a counter associated with some database
entity and allows its control by the <awa:counter> component.

## Counter Component
The counter component is an Ada Server Faces component that allows to increment
and display easily the counter.  The component works by using the <b>Counter_Bean</b>
Ada bean object which describes the counter in terms of counter definition, the
associated database entity, and the current counter value.

```
<awa:counter value="#{wikiPage.counter}"/>
```

When the component is included in a page the <b>Counter_Bean</b> instance associated
with the EL <b>value</b> attribute is used to increment the counter.  This is similar
to calling the <b>AWA.Counters.Increment</b> operation from the Ada code.
<h3>Configuration</h3><table width="100%">
<tr>
<th width="30%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>counters.counter_age_limit</td>
<td>
The maximum age limit in seconds for a pending counter increment to stay in
the internal table.  When a pending counter reaches this age limit, the pending
counter increments are flushed and the table is cleared.  The default is 5 minutes.
</td>
</tr>
<tr>
<td></td>
<td><tt>300</tt></td>
</tr>
<tr>
<td>counters.counter_limit</td>
<td>
The maximum number of different counters which can be stored in the internal
table before flushing the pending increments to the database. When this limit is
reached, the pending counter increments are flushed and the table is cleared.
</td>
</tr>
<tr>
<td></td>
<td><tt>1000</tt></td>
</tr>
</table>


## Model
The <b>Counters</b> module has a simple database model which needs two tables.
The <b>Counter_Definition</b> table is used to keep track of the different counters
used by the application.  A row in that table is created for each counter declared by
instantiating the <b>Definition</b> package.  The <b>Counter</b> table holds the counters
for each database entity and for each day.  By looking at that table, it becomes possible
to look at the daily access or usage of the counter.

![](images/awa_counters_model.png)


----
[Generated by Dynamo](https://github.com/stcarrez/dynamo) from *awa-counters.ads*

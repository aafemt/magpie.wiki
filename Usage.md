This provider recognizes connection strings in form 'odbc://&lt;DSN name&gt;'.

Example script:
```
execute block returns (id varchar(20), n decimal(15,3)) as
begin
 for execute statement
  'select id, n from test_table'
  on external 'odbc://dBase'
  into :id, :n DO
   suspend;
end^
```

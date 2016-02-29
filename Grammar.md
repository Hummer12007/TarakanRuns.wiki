```
root:
  '{' unit '}';
node:
  '{' node-element-list '}';
node-element:
  |'"'identifier'"' ':' value;
node-element-list:
  node-element
  |node-element ',' node-element-list;
identifier:
  letter
  |number
  |letter identifier
  |identifier number;
value:
  id-value
  |str-value
  |int-value
  |node
  |array;
value-list:
  value
  |value ',' value-list;
str-value:
  '"' string '"';
id-value:
  '"'identifier'"';
id-field:
  '"id"' ':' id-value;
status-field:
  '"status"' ':' value;
data-field:
  '"data"' ':' value;
array:
  '[' value-list ']';
unit:
  data
  |request
  |response;
data:
  |team-data
  |timetable-data
  |race-data
  |tarakan-data
  |track-data
  |broker-data
  |client-data
  |request-data;
request:
  id-field
  data-field;
response:
  id-field
  status-field
  data-field;
```
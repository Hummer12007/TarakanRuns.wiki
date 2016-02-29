```
root:
  '{' unit '}';
node:
  '{' node-element-list '}';
node-element:
  |field
  |array;
field:
  '"'identifier'"' ':' value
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
  |data
  |array;
value-list:
  value
  |value ',' value-list;
str-value:
  '"' string '"';
id-value:
  '"'identifier'"';
id-field:
  '"id"' ':' id-value ',';
status-field:
  '"status"' ':' value ',';
data-field:
  '"data"' ':' value ',';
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
  |stadium-data
  |track-data
  |broker-data
  |client-data
  |bet-data
  |request-data;

request:
  id-field data-field;
response:
  id-field status-field data-field;
  
tarakans:
  '[' ('{'tarakan-data'}' ',')+ ']';
team-data:
  id-field
  '"tarakans"' ':' tarakans;
tarakan-data:
  id-field;
race-data:
  id-field
  '"track"' ':' id-value ','
  '"racers"' ':' tarakans;
timetable-data:
  '[' ('{'race-data'}' ',')+ ']';
track-data:
  id-field
  '"lanes"' ':' int-value ','
  '"quota"' ':' int-value;
tracks:
  ('{'track-data'}' ',')+;
stadium-data:
  '['tracks']';

client-data:
  id-field
  '"balance"' ':' int-value;
bet-data:
  '"race"' : identifier ','
  '"tarakan"' : identifier ','
  '"client"' : identifier ','
  '"amount"' : int-value;
broker-data
  '"clients"' : '['('{' client-data '}' ',')+']' ','
  '"bets"' : '['('{' bet-data '}' ',')+']' ',';
```
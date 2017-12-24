## API Queries
They are queries, just like you'd expect, tho not quite SQL or anything.<br>
This is a custom query language, very basic, but powerfull enough for the task and should enable you to present your users
with a field to write their own queries (wooooh), this is what the panel is doing :D.

## Syntax
A query is built out of predicates seperated by and's and or's.

The predicate itself is built of the following constituents:
* The path to the property to compare.<br>
Case insensitive.<br>
E.g. The user group name in a IUser object would be "UserGroup.Name".
* The comparison operator. *Check below.*
* The value to compare against. *Mind the special values, check below.*

Examples are below as well.

## Comparison operators

 Operator | Description
----------|--------------------
\=        | Equals value
\!=       | Not equals value
\~        | Contains value
\!~       | Not contains value
\<        | Less than value
\!>       | Less than or equal to value 
\>        | Greater than value
\!<       | Greater than or equal to value

## Examples

 What you'd want                                                                                   | The query
---------------------------------------------------------------------------------------------------|--------------------------------------------------------
All commands that equal "mycommand"                                                                | command = mycommand
All commands that contain "my" and hav a price higher than 10 points                               | command ~ my and price > 10
All users with a recorded time higher than 0 or with points higher than 0                          | recorded time > 0 or points > 0
All users in group "Viewer" with a recorded time higher than 0 or users with points higher than 0" | group = viewer and recorded time > 0 or points > 0
All Commands with one of the aliasses containing "test"                                            | aliasses ~ test

## Special values
Special values, like null, boolean (true, false) and numbers, are always matched by their meaning.<br>
If you want to match the actual word put the value within double quotes, e.g. "true" or "123".

Dates should be written as (the start of) ISO 8601 strings, e.g. 2017-12-23 or 2017-12-23T23:45.<br>
*The toISOString() method of javascript Date class already outputs this format, yay.*<br>
*See [Wikipedia on ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) on more information about the ISO8601 format.*

Some edge cases of comparisons are not possible due to limitations in logic.<br>
E.g. Matching an array property against a string value is impossible (equals operator), so nothing is returned in the output.<br>
On the other hand you are able to match an array property with strings against containing a string (contains operator).
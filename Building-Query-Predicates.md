An `NSPredicate` object defines the logical conditions for determining whether a record is a match for a query. The `PWCMEQuery` class supports a subset of the predicate behaviors offered by the full `NSPredicate` class.

## Predicate Rules for Query Objects
The predicates you create for your query objects must follow these rules:
* Predicates are based on a format string. You cannot use value or block-based predicates.
* Predicates use only the operators listed in Table 1.
* Predicates operate only on fields containing the following types of data:
  * NSString
  * NSDate
  * NSNumber
* Key names used in predicates correspond to fields in the currently evaluated record. Key names may include the names of the record’s metadata properties such as "creationDate” or any data fields you added to the record. You cannot use key paths to specify fields in related records.
* Predicates support the following variable substitution strings:
  * Use %@ for value objects such as strings, numbers, and dates.
  * Use %K for the name of a field. This substitution variable indicates that the substituted string should be used to look up a field name.
* `BETWEEN` queries are not currently supported.

### Supported Predicate Operators
<table width="100%" >
  <tr>
  <th style="text-align:center;">Operation</th>
  <th style="text-align:center;">Supported Operators</th>
  </tr>
  <tr>
    <td>Basic comparisons</td>
    <td>
     =, ==, >=, =>, <=, =<, <, >!=, <>
    </td>
  </tr>
<tr>
    <td>Basic compound predicates</td>
    <td>
     AND, &&<br>NOT
    </td>
  </tr>
<tr>
    <td>String comparisons</td>
    <td>
     BEGINSWITH
    </td>
  </tr>
<tr>
    <td>Aggregate Operations</td>
    <td>
     IN<br>
     CONTAINS
    </td>
  </tr>
<tr>
    <td>Regular expressions</td>
    <td>
     MATCHES
    </td>
  </tr>
</table>

Specifying an unsupported operator or data type in your query’s predicate results in silent error when you execute the query.

## Sample Predicate Format Strings

To match the contents of a field to a specific value, use a predicate similar to the ones shown in Listing 2. All of the listed predicates generate the same set of results, which in the example means that the favoriteColors field contains the value red. The value in the field must match the value you specify in the predicate exactly. String-based comparisons are case insensitive but otherwise all comparisons must be an exact match of the specified value.

#### Matching a field to a specific value
```obj-c
NSPredicate predicate = nil;
predicate = [NSPredicate predicateWithFormat:@"ANY favoriteColors = 'red'"];
predicate = [NSPredicate predicateWithFormat:@"favoriteColors CONTAINS 'red'"];
predicate = [NSPredicate predicateWithFormat:@"'red' IN favoriteColors"];
predicate = [NSPredicate predicateWithFormat:@"%K CONTAINS %@", @"favoriteColors", @"red"];
```


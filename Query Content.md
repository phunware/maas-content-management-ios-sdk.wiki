The PWCME SDK provides convenient methods that allow you to very easily search and filter for CME content. The primary classes for querying are `PWCMEQuery` and `PWCMEQueryOperation`. You can also leverage the convenience method on `PWCMEContainer` to perform queries.

## PWCMEContainer Query Methods
```objc
- (void)performQuery:(PWCMEQuery *)query
   completionHandler:(void (^)(NSArray *results, NSError *error))completionHandler;
```

Do not use this method when the number of returned records is potentially more than a hundred records; for efficiency, all queries automatically limit the number of returned records based on current conditions. If your query hits the maximum value, this method returns only the first portion of the overall results. The number of returned records should be sufficient in most cases, but to get the entire set of records you must use a `PWCMEQueryOperation` object instead. Query operations also return a maximum number of results, but when they do, they provide a cursor object that you can use to fetch the next batch of results.

This method searches the records with a default priority, which may cause the task to execute after higher-priority tasks. If you want to search records more urgently, please create a `PWCMEModifyRecordsOperation` object with the desired priority. 

####Parameters
`query` - The query object containing the parameters for the search. An exception is thrown if this parameter is nil. 
 - Specify the search condition with NSPredicate in this query (for more information regarding NSPredicate, please see Apple's [Predicate Programming Guide](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/Predicates/AdditionalChapters/Introduction.html#//apple_ref/doc/uid/TP40001789))
 - Specify the return fields
 - Specify the sort information

`completionHandler` - The block to execute with the results. Your block must be capable of running on any thread of the app and must take the following parameters:
 
 - `results`: An array containing zero or more PWCMERecord objects. The returned records correspond to the records in the current container that match the parameters of the query.
 
 - `error`: An error object or `nil` if the record was fetched successfully. Use the information in the error object to determine whether a problem has a workaround.

####Sample Code
```objc
    // Construct the query condition of the predicate.
    NSComparisonPredicate *predicate1 = (id)[NSPredicate predicateWithFormat:@"title LIKE 'engineer'"];
    NSComparisonPredicate *predicate2 = (id)[NSPredicate predicateWithFormat:@"location IN { 'Austin' }"];
    NSCompoundPredicate *compound = [[NSCompoundPredicate alloc] initWithType:NSOrPredicateType 
									    subpredicates:@[predicate1, predicate2]];
    // Construct the query condition and specify the sort fields and desired return fields.
    PWCMEQuery *query = [[PWCMEQuery alloc] initWithFieldName:@"people" predicate:compound];
    query.sortDescriptors = @[[NSSortDescriptor sortDescriptorWithKey:@"createdAt" ascending:YES]];
    query.desiredKeys = @[@"firstName", @"lastName"];
    
    [[PWCMEContainer defaultContainer] performQuery:query 
					     completionHandler:^(NSArray *records, PWCMEQueryCursor *cursor, NSError *error) {
        if (!error) {
            // Process the records
        } else {
            // Failed to delete a record, handle the error
            NSLog(@"Error: %@", error.debugDescription);
        }
    }];
```
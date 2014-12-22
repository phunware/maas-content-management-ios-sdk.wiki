This API is used for query products, you could specify the query condition with `NSPredicate`, and sorting results is available as well.

####Param
`PWCMEQuery` – In which you can specify NSPredicate query condition by `predicate` property, specify NSSortDescriptor sort information by `sortDescriptors` property and specify the desire return fields by `desiredKeys`.

####Callback
`PWCMERecord` – A list of PWCMERecord or nil if no corresponding record found.

`NSError` – When there is error happened, or else nil.

####Sample Code:
```objc
    // construct the query condition of predicate
    NSComparisonPredicate *predicate1 = (id)[NSPredicate predicateWithFormat:@" title like 'engineer' "];
    NSComparisonPredicate *predicate2 = (id)[NSPredicate predicateWithFormat:@"location IN { 'Austin' }"];
    NSCompoundPredicate *compound = [[NSCompoundPredicate alloc] initWithType:NSOrPredicateType 
									    subpredicates:@[predicate1, predicate2]];
    // construct the query condition, and specify the sort fields and desire return fields
    PWCMEQuery *query = [[PWCMEQuery alloc] initWithFieldName:@"people" predicate:compound];
    query.sortDescriptors = @[[NSSortDescriptor sortDescriptorWithKey:@"createdAt" ascending:YES]];
    query.desiredKeys = @[@"firstName", @"lastName"];
    
    [[PWCMEContainer defaultContainer] performQuery:query 
					     completionHandler:^(NSArray *records, NSError *error) {
        if (!error) {
            for (PWCMERecord *record in records) {
                // here you can get the record information
            }
        } else {
            // Failed to delete a record, do something here
            NSLog(@"Error: %@", error.debugDescription);
        }
    }];
```
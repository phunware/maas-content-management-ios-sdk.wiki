This API is used for fetch a specific record.
```objc
- (void)fetchRecordWithID:(PWCMERecordID *)recordID
        completionHandler:(void (^)(PWCMERecord *record, NSError *error))completionHandler
```
####Param
`PWCMERecordID` – In this record you have to specify the ID of record and ID of structure which the content is in.

####Callback
`PWCMERecord` – A dictionary which contains all the information.

`NSError` – When there is error happened, or else nil.

####Sample Code:
```objc
    PWCMERecordID *recordID = …;
    [[PWCMEContainer defaultContainer] fetchRecordWithID:recordID
                                       completionHandler:^(PWCMERecord *record, NSError *error) {
        if (!error) {
		    // Record is fetch successfully, populate the fields and do something here
            NSString *firstName = record[@"firstName"];
            NSString *lastName = record[@"lastName"];
            NSString *title = record[@"title"];
            NSString *location = record[@"location"];
		     …
        } else {
            // Failed to fetch a record, do something here
            NSLog(@"Error: %@", error.debugDescription);
        }
    }];
```
This API is used for fetching one record asynchronously from the current container. Use this method to fetch records that are not urgent to your app’s execution. This method fetches the record with a default priority, which may cause the task to execute after higher-priority tasks. To fetch records more urgently, create a `PWCMEFetchRecordsOperation` object with the desired priority. You can also use that operation object to fetch multiple records simultaneously.
```objc
- (void)fetchRecordWithID:(PWCMERecordID *)recordID
        completionHandler:(void (^)(PWCMERecord *record, NSError *error))completionHandler
```
####Param
`PWCMERecordID` – The ID of the record you want to fetch. This method throws an exception if this parameter is `nil`.

####Callback
`completionHandler` The block to execute with the results. Your block must be capable of running on any thread of the app and take the following parameters:
 
 - `record`: The requested record object. If no such record is found, this parameter is `nil`.
 
 - `error`: An error object, or `nil` if the record was fetched successfully. Use the information in the error object to determine whether a problem has a workaround.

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
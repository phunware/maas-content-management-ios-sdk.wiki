```objc
- (void)saveRecord:(PWCMERecord *)record
 completionHandler:(void (^)(PWCMERecord *record, NSError *error))completionHandler;
```
This method saves the record only if it has never been saved before or if it is newer than the version on the server. You cannot use this method to overwrite newer versions of a record on the server.
 
 This method saves the record with a default priority, which may cause the task to execute after higher-priority tasks. To save records more urgently, create a `PWCMEModifyRecordsOperation` object with the desired priority. You can also use that operation object to save multiple records simultaneously.

####Param
`PWCMERecord` – The record to save. Update the existed one if you specified an ID of record and it's existing, or else create a new record. Throws an exception if this parameter is `nil`.

####Callback
`completionHandler` The block to execute with the results. Your block must be capable of running on any thread of the app and take the following parameters:
 - `record`: The record object you attempted to save.
 - `error`: An error object, or `nil` if the record was saved successfully. Use the information in the error object to determine whether a problem has a workaround.

####Sample Code:
```objc
    PWCMERecordID *recordID = [[PWCMERecordID alloc] initWithStructureID:xxx parentIdentifier:nil];
    PWCMERecord *record = [[PWCMERecord alloc] initWithRecordID:recordID];
    record[@"firstName"] = xxx;
    record[@"lastName"] = xxx;
    record[@"title"] = xxx;
    record[@"office"] = xxx;
    [[PWCMEContainer defaultContainer] saveRecord:record
                                completionHandler:^(PWCMERecord *record, NSError *error) {
        if (!error) {
            // Record is created successfully, do something here
		     …
        } else {
            // Failed to create new record, do something here
            NSLog(@"Error: %@", error.debugDescription);
        }
    }];
```
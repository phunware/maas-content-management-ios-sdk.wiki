This API is used for updating a record. 

####Param
`PWCMERecord` – A dictionary contains all the information you want to update, you have to specify the ID of record in `PWCMERecordID` of `PWCMERecord`, or else a new record will be created.

####Callback
`PWCMERecord` – A record is identical to the one you passed.

`NSError` – When there is error happened, or else nil.

####Sample Code:
```objc
    PWCMERecord *record = …;
    record[@"firstName"] = …;
    record[@"lastName"] = …;
    record[@"title"] = …;
    record[@"location"] = …;

    [[PWCMEContainer defaultContainer] saveRecord:record
                                completionHandler:^(PWCMERecord *record, NSError *error) {
        if (!error) {
            // The record is updated successfully, do something here
		     …
        } else {
            // Failed to update a record, do something here
            NSLog(@"Error: %@", error.debugDescription);
        }
    }];
```
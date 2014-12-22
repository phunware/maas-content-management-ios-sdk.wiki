This API is used for delete a specific record from MAAS server.

####Param
`PWCMERecordID` – A record ID which contains the ID of record and ID of structure that you want to delete.

####Callback
`PWCMERecord` – A record ID is identical to the one you pass.

`NSError` – When there is error happened, or else nil.

####Sample Code:
```objc
    PWCMERecordID *recordID = …;
    [[PWCMEContainer defaultContainer] deleteRecordWithID:recordID
                                        completionHandler:^(PWCMERecordID *recordID, NSError *error) {
        if (!error) {
            // The record is deleted successfully, do something here
		     …
        } else {
            // Failed to delete a record, do something here
            NSLog(@"Error: %@", error.debugDescription);
        }
    }];
```
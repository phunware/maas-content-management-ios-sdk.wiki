This API is used for creating a record. Once it's created successfully, you can find it in our MAAS console, as well as getting it through the fetch API or query API.

####Param
`PWCMERecord` – A dictionary contains all the information you want to save, and the keys of dictionary must exactly match the corresponding ones you defined in content management of MAAS console.

####Callback
`PWCMERecord` – A record is identical to the one you passed, and the record ID is added in `PWCMERecordID`.

`NSError` – when there is any error happened, or else nil.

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
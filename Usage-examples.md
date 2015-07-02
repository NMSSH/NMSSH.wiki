Some usage examples organized by functionality. The list of examples will grow.

## SFTP

### Retrieve a file list

```objc
NMSSHSession *session = [[NMSSHSession alloc] initWithHost:@"127.0.0.1:22" andUsername:@"admin"];
[session connect];

if (session.isConnected) {
    [session authenticateByPassword:@"1234"];

    if (session.isAuthorized) {
        [session.sftp connect];

        NSArray *remoteFileList = [session.sftp contentsOfDirectoryAtPath:@"/"];
        for (NMSFTPFile *file in remoteFileList) {
            NSLog(@"%@", file.filename);
        }
    }

    [session disconnect];
}
```
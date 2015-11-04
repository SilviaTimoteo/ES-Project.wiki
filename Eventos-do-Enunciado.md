
| Evento | Input | Effect| Restriçoes| 
| --------- | --------------- | -------- | ---- |
|  newUser | usr, type, mail  |  Creates a new user with identiﬁer usr, with the given proﬁle type, and with the given e-mail | 1, 2, 3, 4, 5| 
| removeUser | usr |  Removes the registered user usr from GitBob| 6, 14, 24, 43| 
| upgradePremium | usr | Upgrades the proﬁle type of usr from BASIC to PREMIUM | 7, 9 | 
| downgradeBasic | usr |Downgrades the proﬁle type of usr from PREMIUM to BASIC| 8, 9, 31, 45 | 
| addFile | file, size, owner | Adds a new ﬁle file to GitBob, with the given size and owner. The ﬁle starts at version 1. | 10 (axm File), 13, 15, 16, 17,18,39, file adicionado tem BUMode desativado, file adicionado tem estado de partilha Regular| 
| removeFile | file, usr | Removes file from GitBob and records its last version in an archive, if usr has access to the ﬁle; removes the local version of file from all users | 13,18,25,33 | 
| uploadFile | file, usr | Uploads a new version of file to GitBob, if usr has access to the ﬁle | 11(inv),18 , 19,25,34,36,37,38,44,47 | 
|  downloadFile | file, usr | Downloads the current version of file from GitBob, if usr has access to the ﬁle | 13,18,25,26,27| 
| shareFile | file, usr1, usr2  | Gives usr2 access to file from GitBob, if usr1 has access to the ﬁle; also, usr2 downloads the current version of file from GitBob | 13,20,21,22,23,26,27,30,32,36 | 
| removeShare | file, usr1, usr2 | Revokes access permission of usr2 to file, if usr1 has access to the ﬁle; removes the local version of file from usr2     | 12, 20, 21, 22, 28, | 
| changeSharingMode | file, usr, mode | Changes the sharing mode of file to mode, if usr is the owner of the ﬁle | 12(?), 16, 20, 21, 22, 29, 30, 32, 35, 36 |  
| turnOnBU | file, usr | Starts logging the versions of file starting from the current version in GitBob; usr needs to have access to file | 12, 39, 40, 41, 48, 49, 50| 
| turnOﬀBU | file, usr | Stops logging the versions of file and discards all the log associated with file; usr needs to have access to file | 12, 39, 40, 41, 48, 49, 50| 
| downloadFromArchive | file, usr | Downloads the version of file at the time that it was removed from GitBob; usr needs to be a user that had access to file at that moment | 18, 25, 42, 43, 46| 
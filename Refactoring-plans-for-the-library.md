## Refactoring of the architecture

Both FileUpload.ts and Evaporate.ts contain too much code and do too much stuff, this is really bad as it really tanks the maintainability of the code. 

### What's the goal?
To improve the maintainability of the code and the grade in CodeClimate from C to A

### How to accomplish that?
The image below describes how I think we could isolate the code into more meaningful classes:

<img width="826" alt="Screenshot 2020-08-05 at 21 12 57" src="https://user-images.githubusercontent.com/6036005/89454467-08f07f80-d761-11ea-95bf-f07f69d61539.png">

***

**Order of refactoring (Grade in Code Climate):**
1. FileUploadCentral (Would take the Evaporate.ts from an F to D)
2. EvaporateConfigFactory (Would probably take Evaporate.ts from D to A, and EvaporateConfigFactory would be a C)
3. FileUploadMonitoring (Would take FileUpload.ts from F to E) - The main goal here isn't improving maintainability, is to prepare the grounds for FileParts.ts
4. FileParts.ts (Would take FileUpload.ts from E to C, and FileParts.ts would be a C/D)
5. EvaporateConfigValidator is less important, as its impact on the overall grade would be quite small.

## Replace XMLHttpRequest by fetch
We only call it in three places, but we actually reference it in much more places due to the types, and changing it on the `onProgress` callback might be troublesome especially for compatibility issues.

TBD the strategy for refactoring it.
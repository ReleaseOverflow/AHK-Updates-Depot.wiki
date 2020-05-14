# Welcome to my Autohotkey Engine sub-wiki

This application sub-base serves as a means to send update information version text to proprietary Autohotkey Script Engines when they launch.

Its purpose is to be used to notify the user that a new release of the respective Engine is available for download.





## ENGINE MODULE LOGIC BREAK-DOWN (PLAIN WORD)

*1*.) User opens one of the AHK Engine, and at launch, if the Auto_Update_Check command inside of the Ini file is true (1), then download the latest _Current Version Instruction String File_ from the branch pertaining to the genre of the specified Engine, and then the literal specified Engine.

#### Example.

- For StackExchange:
Downloads ->[This Instruction File](https://github.com/ReleaseOverflow/AHK-Updates-Depot/blob/AO-Depot/StackExchange_projekt.cvi)
Reads ->Version and Build Numbers from the downloaded text.

------


*2*.) The Engine then reads the downloaded .cvi (Cloud Version Instruction) file, parsing the output into variables, proceeding to cut up the strings, removing everything except for what is needed by the given Engine's compiler input.

#### Example.

- Reads ->Version and Build Numbers from the downloaded text ([This Instruction File](https://github.com/ReleaseOverflow/AHK-Updates-Depot/blob/AO-Depot/StackExchange_projekt.cvi)).

------


*3*.) Run the If/Then logic that checks that if the downloaded string version is higher than the in-built version string, then prompt the user to download, and / or make a section of the GUI notify you of pending releases when they are found to occur.

#### Example.

- If (CloudStringVerion) > (BakedStringVersion) ->New Version available.  Else, Return.

------


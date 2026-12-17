Hi Juan, I've updated DocumentUploadControllerTest in DEVWB to the latest version (310 lines). Copado had the older 308-line version. I've committed it with DocumentUploadController to US-0004943. Please pick up the latest commit for the next validation.

Note that the validation will still fail until Mahesh fixes line 44 in DocumentChecklistFileCountHandler ('Variable does not exist: tmpVar1'), because my tests also insert file links and trigger it.

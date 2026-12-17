Hi Juan, I've updated DocumentUploadControllerTest in DEVWB to the latest version (310 lines). Copado had the older 308-line version. I've committed it with DocumentUploadController to US-0004943. Please pick up the latest commit for the next validation.

Note that the validation will still fail until Mahesh fixes line 44 in DocumentChecklistFileCountHandler ('Variable does not exist: tmpVar1'), because my tests also insert file links and trigger it.



Hi Juan and Mahesh, I went through the validation log. There are three causes:

US-0004943 (mine): Copado has an older version of DocumentUploadControllerTest (308 lines). The latest one (310 lines) runs its test data in system mode, so it won't fail on field access now that the Admin profile was removed from the package. I'll commit the latest version now.
Mahesh: DocumentChecklistFileCountHandler.recalculate, line 44, throws 'Variable does not exist: tmpVar1' from the DocumentChecklistFileCount trigger. It fails every test that inserts a ContentDocumentLink, including mine, so it needs a fix before we revalidate.
Mahesh: DocChecklistControllerTest expects active Document Types and existing records in the org, and staging has none, so it fails with 'At least one configured active Document Type is required' and 'List has no rows.'


Hi Juan, I verified the deployment in INT. Everything else looks good, but the permission sets weren't deployed as expected. I fixed them manually in INT:

Document Checklist Item object permission: Edit was missing on the Document Checklist Items object, so I added it.
Apex Class Access: these three classes were missing, so I added them:
DisplayDocumentChecklistItemsController
DocumentChecklistFileCountHandler
DocumentUploadController

Since these were manual changes in INT, could you please make sure the permission sets (BKU_WB_RM and BKU_WB_CPO)

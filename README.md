SFWB-136, new fields on Deal Document and Content Version

AC1: Deal Document (BKU_Deal_Document__c)

New field: Document Placeholder (BKU_Document_Placeholder__c). A lookup to Document Placeholder (BKU_Document_Placeholder__c) that links each Deal Document to its placeholder. Added to the Deal Document page layout.
Modified field: Unique Key (BKU_Unique_Key__c). Updated to Text(200), Unique and External ID, with the description updated to "Deal Record ID + Document Placeholder Record ID". This prevents duplicate Deal Document records for the same Deal and placeholder. [confirm: the automation that fills in the key is in this story or a later one]
Deprecated field: Document Checklist Item (BKU_Document_Checklist_Item__c). Relabelled "-D Document Checklist Item" and removed from the Deal Document page layout. The field wasn't deleted, so existing data and references stay safe.

AC2: Review Status

Review Status now has only New, Pending and Accepted active. The other values were deactivated, not deleted, so existing records keep their values.

AC3: Status Reason

Description updated from "Required when Review Status = Rejected" to "Required when Review Status = Pending."

AC4: Content Version, 6 new fields

Field	API name	Type
Error Message	BKU_Error_Message__c	Text(255)
SharePoint Document URL	BKU_SharePoint_Document_URL__c	URL
Sync Status	BKU_Sync_Status__c	Restricted picklist (Synced, Not Synced, Error)
Sync Timestamp	BKU_Sync_Timestamp__c	Date/Time
Latest Current Until	BKU_Latest_Current_Until__c	Date
Status	BKU_Status__c	Formula (Text)

Status formula (the story left the type to the developer). It's always up to date and needs no scheduled job:

IF(ISBLANK(BKU_Latest_Current_Until__c), "",
   IF(TODAY() <= BKU_Latest_Current_Until__c, "Current", "Expired"))
Current: today is on or before Latest Current Until.
Expired: today is after Latest Current Until.
Blank: Latest Current Until is empty.

Security

Deal Document fields: access given through the permission sets, as per the story:
BKU WB RM and BKU WB CPO: Read/Edit on Document Placeholder and Unique Key.
BKU_SF_MuleSoft_SharePoint: Read.
Content Version fields: Salesforce doesn't support field-level security on Content Version custom fields. File access follows file sharing, so the fields don't appear in permission sets, and no field permissions exist for any Content Version field in the org, including the SFWB-72 fields. So instead:
Error Message, SharePoint Document URL, Sync Status, Sync Timestamp and Latest Current Until are read-only on the Content Version page layout. Users can view but not edit them. MuleSoft updates them through the API, which the page layout doesn't affect.
Status is a formula field, so it's always read-only.
System Administrator and System Administrator - Integrations profiles were given access to the new Deal Document fields, so Apex tests don't fail on field access during deployment.

Technical notes

The project's sourceApiVersion was raised from 61.0 to 68.0. The retrieved permission sets contain viewAllFields (View All Fields), which isn't valid in API 61.0 and was making permission set deployments fail.
The Content Version field API names follow Salesforce naming: BKU_Latest_Current_Until__c, without the space shown in the story.

Deployment components

CustomField:
BKU_Deal_Document__c.BKU_Document_Placeholder__c
BKU_Deal_Document__c.BKU_Unique_Key__c
BKU_Deal_Document__c.BKU_Document_Checklist_Item__c (label change)
Review Status (picklist values)
Status Reason (description)
CustomField: the 6 ContentVersion.BKU_…__c fields above
Layout: the Deal Document page layout [layout name]
Layout: the Content Version page layout [layout name] (read-only fields)
PermissionSet: BKU_WB_RM, BKU_WB_CPO, BKU_SF_MuleSoft_Sharepoint
Manual step: give System Administrator and System Administrator - Integrations profiles access to the new Deal Document fields, if they're not part of the deployment

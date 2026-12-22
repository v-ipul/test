AND(
    NOT($Permission.BKU_SharePoint_Sync),
    OR(
        AND(
            ISNEW(),
            OR(
                NOT(ISBLANK(BKU_Error_Message__c)),
                NOT(ISBLANK(BKU_SharePoint_Document_URL__c)),
                NOT(ISBLANK(BKU_Sync_Timestamp__c))
            )
        ),
        AND(
            NOT(ISNEW()),
            OR(
                ISCHANGED(BKU_Error_Message__c),
                ISCHANGED(BKU_SharePoint_Document_URL__c),
                ISCHANGED(BKU_Sync_Status__c),
                ISCHANGED(BKU_Sync_Timestamp__c)
            )
        )
    )
)




SELECT Parent.Name, Field, PermissionsRead, PermissionsEdit
FROM FieldPermissions
WHERE Field IN ('ContentVersion.BKU_Latest_Current_Until__c', 'ContentVersion.BKU_Status__c')



SELECT QualifiedApiName, Label, DataType
FROM FieldDefinition
WHERE EntityDefinition.QualifiedApiName = 'ContentVersion'
AND QualifiedApiName LIKE 'BKU%'


SELECT Parent.Name, Field, PermissionsRead, PermissionsEdit
FROM FieldPermissions
WHERE SobjectType = 'ContentVersion'

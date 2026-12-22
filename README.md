Hi Ben, thanks for following up! My Public name looks fine, so I don't need to change that.However, my Full name field (which is locked by the admin) is currently showing this text instead of my name: User has been successfully added to the mentioned group "sg A....   Could you please let Vamshee know so they can fix it on the back end, or should I reach out to them directly? I've attached a screenshot for reference. Thanks!


That makes total sense—thanks for looking into it, Ben! I'll wait to hear back from you on the next steps.


IF(ISBLANK(BKU_Latest_Current_Until__c), "",
   IF(TODAY() <= BKU_Latest_Current_Until__c, "Current", "Expired"))


   SELECT Parent.Name, Field, PermissionsRead, PermissionsEdit
FROM FieldPermissions
WHERE SobjectType = 'ContentVersion' AND Field LIKE 'ContentVersion.BKU_%'

/*<fieldPermissions>
    <editable>true</editable>
    <field>ContentVersion.BKU_Error_Message__c</field>
    <readable>true</readable>
</fieldPermissions>*/

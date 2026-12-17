/lightning/o/DocumentChecklistItem/new?defaultFieldValues=ParentRecordId={!BKU_Loan_Inquiry__c.Id},BKU_Loan_Inquiry__c={!BKU_Loan_Inquiry__c.Id}


-------------


/lightning/o/DocumentChecklistItem/new?defaultFieldValues=ParentRecordId={!IF(ISBLANK(BKU_Loan_Inquiry__c.Id), "", BKU_Loan_Inquiry__c.Id)},BKU_Loan_Inquiry__c={!IF(ISBLANK(BKU_Loan_Inquiry__c.Id), "", BKU_Loan_Inquiry__c.Id)}


--------------

import DocumentUploadModal from 'c/documentUploadModal';
Replace the body of his handleUploadClick(event), which currently shows the "not included" toast, with:
js
async handleUploadClick(event) {
    const result = await DocumentUploadModal.open({
        size: 'large',
        label: 'Upload document',
        documentChecklistItemId: event.currentTarget.dataset.id
    });
    if (result === 'uploaded') {
        this.isLoading = true;
        try {
            await refreshApex(this.wiredResult);
        } finally {
            this.isLoading = false;
        }
    }
}


New field added as part of development: Valid For Days on Document Checklist Item

Field Label	Field API Name	Data Type	Description
BKU Valid For Days	BKU_Valid_For_Days__c	Number	Validity period (in days) for the document placeholder, taken from the Document Type Settings decision matrix for its Document Type.

Why it's needed

The Upload screen needs the Valid For value for each placeholder. It shows it in the read-only Valid For (Days) field and uses it to calculate Current Until (Document Date + Valid For Days).
Example: Document Date 1 June 2026 + 90 days = Current Until 30 August 2026.
Storing the value on the placeholder means the Upload screen doesn't have to read the decision matrix directly. That avoids extra Business Rules Engine access for RM and CPO users.

Security: Read access for WB users, the same as the other Document Checklist Item fields.

Discussed and agreed with Abhi.

--------------


Apex Classes

DocumentUploadController
DocumentUploadControllerTest

Lightning Web Components

documentUploadModal (new)
displayDocumentChecklistItems (Mahesh's component, updated to open the Upload modal)

Custom Field

DocumentChecklistItem.BKU_Valid_For_Days__c (Number)

Permission Sets

BKU_WB_RM and BKU_WB_CPO
Apex Class Access: DocumentUploadController
Read access on DocumentChecklistItem.BKU_Valid_For_Days__c




Hi Juan, thanks for validating. It's the same issue as SFWB-95: the new field DocumentChecklistItem.BKU_Valid_For_Days__c was deployed without field access for the deployment user, and the controller reads the placeholder in user mode, so the tests can't see the field.

Could you please add this as a manual step before validation, in INT and in the later environments:

Give Read and Edit on DocumentChecklistItem.BKU_Valid_For_Days__c to the System Administrator and System Administrator - Integrations profiles.

Please also confirm that profile access exists in INT for the SFWB-72 fields the tests use:

Document Checklist Item: Files__c, BKU_Latest_Current_Until__c
ContentVersion: BKU_Document_Date__c, BKU_Expiration_Date__c

After that, the validation should pass with coverage above 75%. Thanks!"


-------------


BKU Valid For Days
API name: BKU_Valid_For_Days__c



Hi Juan, thanks for trying. I think the cause is on our side: the tests run as the deployment user, and the new field BKU_Valid_For_Days__c and its access are deployed in the same package, so the tests couldn't see the field yet. I've updated DocumentUploadController and DocumentUploadControllerTest so they no longer depend on the deployment user's field access. Record sharing is still enforced. Both pass in DEVWB with [X]% coverage. Could you please pick up the latest versions and try the deployment again? That should avoid needing a change set or a Copado case.




Same here. I didn't use or enable that permission during my development either, and nothing in SFWB-111 depends on it. I agree we should exclude it from the profile deployment.

-------------

Hi Juan,

A quick update on SFWB-96 (Document Checklist Items related list on the OnePATHE Opportunity pages), which is going to production:

What happened: yesterday my SFWB-96 deployment caused an issue for Pratik in INT, so he updated his part directly in INT.
My metadata: SFWB-96 updates 3 Lightning record pages for the OnePATHE Opportunity record types.
What I found in INT: 2 of the 3 pages have my changes. "Loan - OnePATHE (Pay-Down, Pay-Off or Advance)" didn't, so I've updated that page directly in INT. Everything else for SFWB-96 is in place.

For the production deployment: could you please retrieve the latest version of these 3 pages from INT into the branch, so production gets both Pratik's changes and mine, and his fix isn't overwritten? Please also add the 'Loan - OnePATHE (Pay-Down, Pay-Off or Advance)' page as a manual-check item, so we confirm the Document Checklist Items list is on it after deployment.

Thanks!

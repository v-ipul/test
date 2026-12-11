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


-------------


BKU Valid For Days
API name: BKU_Valid_For_Days__c

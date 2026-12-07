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


Hi [BA name],

While testing story 111, I found a Salesforce platform limitation: a Document Checklist Item can be associated with only one file. When a second file is added to the same placeholder, Salesforce rejects it with:
'FIELD_INTEGRITY_EXCEPTION: You can only associate a checklist item with one file.'

The upload screen itself supports selecting and uploading multiple files, as the acceptance criteria require, but because of this limitation only one file can be attached directly to each document placeholder.

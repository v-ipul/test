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

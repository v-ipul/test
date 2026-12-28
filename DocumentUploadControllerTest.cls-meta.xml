<targetConfigs>
    <targetConfig targets="lightning__RecordPage">
        <objects>
            <object>Account</object>
            <object>BKU_Loan_Inquiry__c</object>
        </objects>
    </targetConfig>
</targetConfigs>



get isLoanInquiry() {
    return this.objectApiName === 'BKU_Loan_Inquiry__c';
}

// AC11 (SFWB-109): Add Placeholder button on Relationship and Loan Inquiry
get showAddPlaceholder() {
    return this.isRelationship || this.isLoanInquiry;
}

<template if:true={showAddPlaceholder}>
    <lightning-button label="Add Placeholder" icon-name="utility:add" variant="brand" onclick={handleAddPlaceholder}></lightning-button>
</template>

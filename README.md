SFWB-109: Solution Approach

Reused the existing Documents component (displayDocumentChecklistItems) on the Loan Inquiry record page.

Record page: added Details / Documents / Related tabs, put the component in the Documents tab, and activated the page.
LWC:
added Loan Inquiry as a supported object in meta.xml
the Add Placeholder button now shows on Loan Inquiry
the Current Until column is now sortable
Data: on Loan Inquiry, the list shows Document Placeholders linked through BKU_Loan_Inquiry__c.

Out of scope: Add Placeholder (SFWB-118) and Upload (SFWB-119).
Metadata: LWC displayDocumentChecklistItems, Loan Inquiry FlexiPage.

SFWB-118: Solution Approach

Extended the existing Add Document Placeholder modal to Loan Inquiry. Records are saved to the Document Placeholder object.

Apex: getActiveDocumentTypes and createDocumentPlaceholder now accept Loan Inquiry ids. The existing logic already handles the lookup, the duplicate check, Status New and the 0-file count. (AC3: keep one: "document types configured for Loan Inquiry" / "same document types as Relationship".)
LWC: Applies To shows the Loan Inquiry name, and the subtitle and duplicate message are specific to Loan Inquiry. Validation, Requirement default, Category, Description and Cancel are reused from Relationship.
Test class: added Loan Inquiry coverage.

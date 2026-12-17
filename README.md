For production, the INT version of this page now has both changes.

I undo my manual change in INT. You back-deploy the page from INT to DEVWB, which brings in Pratik's checkbox. I then add the related list in DEVWB, and we redeploy it to INT through Copado.

Hi Mahesh, I have a small family function today. If anything about me or my stories comes up in the 'INT Deployment' chat, or if you need me for anything, could you message me on Slack? I'll respond within a couple of minutes. I'll still join our standup call. Thanks a lot!



Sure, here are the manual steps for SFWB-96. Thanks for capturing it in the baseline!"

Manual step: SFWB-96, Document Checklist Items related list on "Loan - OnePATHE (Pay-Down, Pay-Off or Advance)"

Part 1: Page layout (adds the related list and its columns)

Setup → Object Manager → Opportunity → Page Layouts → open BKU - Loan - OnePATHE (Pay-Down, Pay-Off or Advance) → Edit.
In the palette, click Related Lists → drag Document Checklist Items to directly below Stage History.
Click the wrench on Document Checklist Items and set these columns, in this order:
Name
Status
Required
Received Document
Last Modified Date
Last Modified By
Owner Name
Under Buttons, make sure New is selected → OK.
Save. If prompted, choose to overwrite users' customized related lists.

Part 2: Lightning record page (Enhanced List)

Open any Opportunity with the record type Loan - OnePATHE (Pay-Down, Pay-Off or Advance) → gear icon → Edit Page.
Open the Related tab → select the Related Lists component.
Set Related List Type to Enhanced List.
Save. Don't change the page activation.

Verify

Open a Pay-Down, Pay-Off or Advance Opportunity → Related tab.
Document Checklist Items appears below Stage History, with the 7 columns in order and a New button.
Pratik's checkbox is still on the page.

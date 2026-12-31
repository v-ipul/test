Hi Kavita, sure. You can validate it in two places:

1. Configuration (Setup)
Setup → Object Manager → Content Version → Page Layouts → Content Version Layout. The new fields (Document Date, Expiration Date, Latest Current Until and the sync fields) are marked read-only, with the lock icon.

2. As an RM user (functional check)

Log in as an RM test user, for example Paul.
Open a file → View File Details (the Content Version detail page).
The fields are visible.
Click Edit. The fields are greyed out and can't be changed.

That covers "users can view but not edit them." Only the MuleSoft integration user updates these fields, through the API.

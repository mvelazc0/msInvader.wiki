Supported Techniques
 
read_email
Supported Methods: Graph, EWS
Description: Simulates the action of reading emails from a specified mailbox. This technique can demonstrate data access and potential exfiltration capabilities.
Parameters:
auth_type: Authentication type used. Values range from 1 to 3, with each representing a different authentication mechanism.
method: Specifies whether to use Graph API or EWS.
mailbox: The target email address from which emails will be read.
limit: The maximum number of emails to read.
create_rule
Supported Methods: Graph, EWS, REST
Description: Creates an email rule that can automatically forward emails to another address if they contain specified keywords. This simulates an attacker's ability to discreetly exfiltrate information.
Parameters:
auth_type: Authentication type used.
method: The method to be used (Graph, EWS, or REST) for creating the rule.
mailbox: The email address on which the rule will be created.
rule_name: The name of the created rule.
forward_to: The email address to which matching emails will be forwarded.
body_contains: A keyword to trigger the rule. Emails containing this keyword in their body will be forwarded.
enable_email_forwarding
Supported Methods: REST
Description: Enables automatic forwarding of all emails from a specified mailbox to another email address. This technique could be used to simulate the unauthorized diversion of email traffic.
Parameters:
auth_type: Authentication type used.
method: This technique uses REST.
mailbox: The mailbox from which emails will be forwarded.
forward_to: The destination email address for forwarded emails.
add_folder_permission
Supported Methods: REST, EWS
Description: Grants a user permissions to access a specific folder within another user's mailbox. This can simulate scenarios where sensitive information is made accessible to unauthorized users.
Parameters:
auth_type: Authentication type used.
method: Specifies whether to use REST or EWS.
mailbox: The mailbox containing the folder to which permissions will be added.
folder: The folder for which permissions are being granted.
grantee: The user being granted access to the folder.
access_rights: The level of access being granted (e.g., Owner, Author).
add_mailbox_delegation
Supported Methods: REST
Description: Grants a user full access to another user's mailbox. This technique is critical for simulating insider threats or compromised account scenarios where full mailbox control is obtained.
Parameters:
auth_type: Authentication type used.
method: This technique uses REST.
mailbox: The mailbox to which access will be delegated.
grantee: The user being granted access to the mailbox.
access_rights: The type of access being granted. In this case, "FullAccess".
run_compliance_search
Supported Methods: REST
Description: Executes a compliance search for specified keywords across mailboxes. This can be used to simulate the search for sensitive or regulated information by an unauthorized actor.
Parameters:
auth_type: Authentication type used.
method: This technique uses REST.
keyword: The keyword to search for.
name: The name of the compliance search.
create_mailflow_rule
Supported Methods: REST
Description: Establishes a mail flow rule to automatically forward emails. This technique can simulate the redirection of specific or all email traffic based on defined criteria, potentially for malicious purposes.
Parameters:
auth_type: Authentication type used.
method: This technique uses REST.
forward_to: The email address to which emails will be forwarded.
name: The name of the mail flow rule.


| Technique                | Graph | EWS | REST |
|--------------------------|:-----:|:---:|:----:|
| read_email               | X     | X   | NA   |
| create_rule              | X     | X   | X    |
| enable_email_forwarding  | NA    | NA  | X    |
| add_folder_permission    | NA    | X   | X    |
| add_mailbox_delegation   | NA    | NA  | X    |
| run_compliance_search    | NA    | X   | NA   |
| create_mailflow          | NA    | NA  | X    |

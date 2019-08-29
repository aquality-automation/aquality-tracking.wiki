## Permissions: 
* **View:** Global Admin
* **Edit:** Global Admin

## How to Open
1. Menu Bar > User Name > Administration
1. Side Bar > Application Settings

## General Settings
* Audits Module - Enable/Disable [Audits feature](https://github.com/aquality-automation/aquality-tracking/wiki/Audit)
* LDAP Authorization - Enable/Disable LDAP Authorization
* Base Authorization - Enable/Disable Base Authorization (Enabled by default. To disable it you need to setup LDAP Authorization first)
* Save button to save this section

## LDAP Settings
This section is visible only when LDAP Authorization Enabled. Fill all fields to be able to log in with LDAP credentials.
* Save button to save this section

## Email Settings
* Default Email Pattern - Pattern that will be used to generate user Email and User Name when you creating Users on [Users page](https://github.com/aquality-automation/aquality-tracking/wiki/Users)
> Example %FN{2}%.%LASTNAME%@example.com: For John Doe will result to jo.doe@example.com

> %FN% - First Name first letter
> %LN% - Last Name first letter
> %FN{n}% - First Name first n letters
> %LN{n}% - Last Name first n letters
> %FirstName% - Full First Name
> %LastName% - Full Last Name
* Email Notifications - Enable/Disable Email Notifications
* SMTP settings - Fields are shown only if Email Notifications Enabled (Fill all fields to be able to send [Test Run Reports](https://github.com/aquality-automation/aquality-tracking/wiki/Test-Run-View) and [Audit notifications](https://github.com/aquality-automation/aquality-tracking/wiki/Audit-Notifications).)
* Save button to save this section


#Contact Edit Page

UX Pin URL (visual design)



##Functional Description
Screen is used to edit contact information, add a contact to favor contacts to appear on contact dash and add or read any conversations on this contact record


##Security Concerns
####Use Contacts (useContacts)
Right needed to get to contact edit

####View Contacts You Do Not Own (viewOtherContacts)
Without this right user can only edit contacts they own

####Edit Contacts You Do Not Own (editOtherContacts)
With this right changes can be made to contacts that do not belong to the user

####View Companies You Do Not Own (viewOtherCompanies)
With this right user will see the company jump link in Contact Info section. It will take user to the company edit page for the contacts selected company.

####Delete Public Contacts (deleteContacts)
This right is only used if user does not own the selected contact
Right is needed to delete a contact the user does not own

####Use Activities (useActivities)
Right is need to view Conversations
Right is used to display the option to create a new conversation

####Edit GL Company Access (adminsetup_glcompanyaccess)
Right is need to view Access Restrictions.
This right allows users to add or remove access restrictions on selected contact


##Preferences / System Settings
In Transaction Preferences
Use Contact Folders (UseContactFolders)
In Transaction Preferences
Use WWP (UseWWP)
In Security Groups on Global Security Settings Tab
Enable GL Company Access Restrictions (RestrictToGLCompany)

In Security Groups on Global Security Settings Tab
Show GL Company Access Restrictions Setup (ShowICTSetup)


##Actions
**Add Avatar**
Uploads an image to set on a contact
Need to click on WMJ face with a ? on it and it open a select open file window
It will display at 50px  X 50px no matter the size uploaded

**Remove Avatar**
Removes uploaded image set as selected contacts avatar
Located under the more button option

**Add To Favorites**
Adds select contact to contact dash under the favorites section which is always displayed
A white star at top of page means contact is not a favorite contact.
To add to favorites just click on the white star which will add contact to favorites on contact dash and the star will turn yellow

**Remove From Favorites**
removes selected contact from contact dash under favorites section.
A yellow star at the top of page means contact is a favorite contact.
To remove from favorites just click on yellow star which will remove selected contact from the contact dash and the star will turn white.

**Delete Contact**
Delete appears under the more button
it will not display if selected user is not contacts owner and they do not have the rights to “edit others contacts” and delete contacts.
Add Address
Creates a new address for selected contact
Button will only display if user owns the contact or the user has the right to “edit others contact”
Add Conversation
Creates a new conversation for the selected contact
Button only displays if user has the right to “use Activities”
Add Or Remove Access Restrictions
Option only appears if the global option to “Enable GL Company Access Restrictions” is checked and either global option to “show gl company access restrictions setup” or user has the right to “edit gl company access“.
Can be found under details at the bottom on the edit details page
Company Link Button
Link to open up the editing of the company on the selected contact
Will only display if user has the right “view companies you do not own” or user is the company owner 
Current Level Link Button
Link to open up the Win Without Pitching history on this contact
Will only display if system preference to use WWP is checked and there is a history set on that contact
Address Link Button
Link to open up google maps to the contacts address

Required Fields
First Name if no last name is entered
Last Name if no first name is entered




Special Calculations
List any special calculations on the form


Customizations
Customization “legacy roles” was removed because legacy stuff was not going to be included in Plat. If needed it will need to be added back


Change Log
List version, person and what changed on a screen

Release
Who
Description















Open Issues
In mobile text fields can not be click into so no data can be added
Under more, add an add opportunity
Convert the in page buttons.



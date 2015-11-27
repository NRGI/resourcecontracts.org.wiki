There are different independent components in the system - Admin system, database, indexing component, API and subsites. Any add, update or delete in the metadata fields means that the change needs to be reflected in all the components.

The following items serve as a checklist that needs to be consulted with during change in the metadata field

1. Change in the admin contract metadata add/edit form and contract view page
1. Fix the field in the database. Since we are using json based schema for the contract metadata, any change in the metadata means that they needs to be manually fixed in each existing record. For eg, if the string metadata is now array, then all those values in string now needs to be converted to array. The database update script needs to be changed for each change.
1. Check the indexing function, which gets called when the contract is published. 
1. Update the API to reflect the change in the metadata. 
1. Update the API unit tests.
1. Update the subsite views (contract summary page, and contract view page if needed)
1. Update the CSV download columns
1. Test and manually verify the publishing process so that the metadata is reflected from admin to subsite.
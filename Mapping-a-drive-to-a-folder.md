To map a file server share to a specific drive, you need to do the following.

-Open group policy management  
-Create new group policy  
-Right click then edit  
-Navigate to User Configuration > Preferences > Windows Settings > Drive Maps  
-Right click Drive Maps and select 'New' > 'Mapped Drive'  
-Set location to the location of the share  
-Select and drive letter  
-Navigate to common tab  
-Select 'item-level targeting'  
-Select a 'Security Group' under the Targeting box  
-Set the desired security group (in our case our Sales group)
-Hit Apply then OK

That is how you share a specific drive letter to a group.
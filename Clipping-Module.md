Clipping Module is primarily designed to pin (or clip) different annotations of different contracts so that they could be compared, shared, downloaded or printed. With this module, one can browse different contracts, select the annotation(s) one is interested in (meaning clip those annotation), and then view those clipped annotations in one place.

From the Jed's slides, it appears that Clipping modules applies to contracts as well. It's not clear whether that clipping contract means clipping all the annotations belonging to that contract. [need to verify].

To do saving and sharing of the clips, we could make use of browser-local-storage or develop user module to handle. 

#### Local Storage

This is the most easy option as the clipped annotations will be saved locally. There would be no concept of saving as such, since the once the annotation are added to the storage, they will be saved in the local storage, unless the browser cache is cleared. Sharing such annotation means that these clips need to be sent to server, prepare a page listing all those clips and generate unique URL. That url will then be shared by the user. However if the user changes the computer, the user has to again clip those annotations. Or If some other users uses the computer where the clips are done, then those clips will appear. 

#### User Module

There could be two different mechanisms by which we could achieve the user functionality.

##### Use of email address only

There won't be concept of users, but the user will be able to save the clips, share the clips, retrieve the clips using his email address. The clips will be stored in the local storage until saved manually. When the user saves the clips, the system will prompt for the email address. Saving the clips will store those clips in the server against the email address as follows. 

email | clip_id | clip_data
------|-------| ---------
test@gmail.com | a7b3ff0a90c91026fc871ff2b013224b | { annotation_id:514, annotation_id: 314}
new@gmail.com | a68a1f4704f9a498e8525156ad7e849a |{ annotation_id:891, annotation_id: 514, annotation_id: 71}

Then the system will send email to the user with the link of the saved clips like http://rc.org/clips/a7b3ff0a90c91026fc871ff2b013224b. Clicking on the link will retreive all the saved clips in the local storage. 


##### Use of proper user authentication (username/password)

This requires the development of proper user module. The user will be able to register and login. They will be required to login to the system to do the save and share of the clips. Whenever the user logs-in, the saved clips will be retreived from the server into the local storage. 

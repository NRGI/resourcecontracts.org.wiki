Clipping Feature is primarily designed to pin (or clip) different annotations of different contracts so that they could be compared, shared, downloaded or printed. With this module, one can browse different contracts, select the annotation(s) one is interested in (meaning clip those annotation), and then view those clipped annotations in one place.

## Local Storage

This is the most easy option as the clipped annotations will be saved locally. There would be no concept of saving as such, since the once the annotation are added to the storage, they will be saved in the local storage, unless the browser cache is cleared. Sharing such annotation means that these clips need to be sent to server, prepare a page listing all those clips and generate unique URL. That url will then be shared by the user. However if the user changes the computer, the user has to again clip those annotations. Or If some other users uses the computer where the clips are done, then those clips will appear



Feature of clipping are explained below :

### View Clip
* On the header of contract list page there is a visible blue button written in it "view clip" text along with the total numbers of clips wrapped in a bracket. 
* Initially, when there is no any clips, the count inside the bracket will be shown "0".
* The hide text just off the button triggers the view clip button to disappear form the header. 
* In order to make the button visible again, it is necessary to go to contract view page or summary page and click the clip icon at right side of page beside the download and share button. 

![header](https://cloud.githubusercontent.com/assets/8087920/18777804/d6cbc624-8190-11e6-8c42-2738e6ca30df.png)

### Clip Button
* In contract view page or summary page, clip mode can be enable or disable by clicking the clip icon as mentioned above. 
*When clip mode is on, annotations listed on the left sidebar can be clipped individually by clicking the add to clip view icon (clip icon with + sign). 
* Similarly, all of the annotation can be clipped at once by clicking clip all text just above the annotation lists. Same thing goes with contract summary page.

![clip_off](https://cloud.githubusercontent.com/assets/8087920/18777824/f97169c2-8190-11e6-800e-1f5f1819c324.png)

![clip_contractpage](https://cloud.githubusercontent.com/assets/8087920/18777848/0fb28f9a-8191-11e6-96e5-c1009a730827.png)

### Clip page

* Click the "view clip" button which takes to clip list page .
* Clip Page contain Download, save and print buttons at the right side of the page can be clicked to download, save and print the selected clips respectively.
* Check and uncheck box are available in leftmost corner of clip list .
* Clipped annotation can be viewed individually in popup by clicking on view icon on right of each table row.

![clip_page](https://cloud.githubusercontent.com/assets/8087920/18777874/390c57a4-8191-11e6-91ac-c503dd466bd9.png)

### Download
* CSV

 CSV download the clipped annotation in CSV format .

* PDF

Downloading in pdf format is little more time consuming  because the clipped pdf files are zipped and uploaded to Amazon s3 and then downloaded. 

## Save

The save action allows the selected clipped annotation to save in database from localstorage by generating a unique url. On saving the clipped annotation Share button is enabled. Share button allows to share the unique clip url in facebook, twitter, google plus or email.

![share](https://cloud.githubusercontent.com/assets/8087920/18777877/3d5f009a-8191-11e6-803a-4223e6ae3ce0.png)

### Print

Print button allows you to print clipped annotation .

### Clear Clips
 On clicking clear clips button delete all the clips from local storage.
On the header of contract list page there is a visible blue button written in it the "view clip" title along with the total numbers of clips wrapped in a bracket. At very first when there is no any clips, the count inside the bracket will be shown "0". The hide text just off the button triggers the view clip button to disappear form the header. In order to make the button visible again, it is necessary to go to contract view page and click the clip icon at right side of page beside the download and share button which is not so convincing. For better user experience it would be better to replace the clip button with switch which can turn the clip mode on and off.

![header](https://cloud.githubusercontent.com/assets/8087920/18777804/d6cbc624-8190-11e6-8c42-2738e6ca30df.png)

In contract view page, clip mode can be turned on and off by clicking the clip icon as mentioned above. When clip mode is on, annotations listed on the left sidebar can be clipped individually by clicking the add to clip view icon (clip icon with + sign). Or, all of the annotation can be clipped at once by clicking clip all text just above the annotation lists. Same thing goes with contract summary page.

![clip_off](https://cloud.githubusercontent.com/assets/8087920/18777824/f97169c2-8190-11e6-800e-1f5f1819c324.png)

![clip_contractpage](https://cloud.githubusercontent.com/assets/8087920/18777848/0fb28f9a-8191-11e6-96e5-c1009a730827.png)

Click the "view clip" button on loads clip list page where all the clips are listed. Download, save and print buttons at the right side of the page can be clicked to download, save and print the selected clips respectively. However, if any of the clips seems not necessary to take into account, uncheck the check box at the leftmost corner of the clip list table. Clips can be viewed individually in popup by clicking on view icon on right of each table row.

![clip_page](https://cloud.githubusercontent.com/assets/8087920/18777874/390c57a4-8191-11e6-91ac-c503dd466bd9.png)

There are two option of formatting when downloading. Namely, csv and pdf. Downloading in pdf format is little more time consuming than downloading otherwise because the clipped files are zipped and uploaded to Amazon s3 and then downloaded. The save action allows the selected clips to be saved in database which also generates a unique key and also clicking the save buttons triggers the share button to be seen on the seen. Share button allows to share the clip or in other word the saved clips with unique key to be shared on facebook, twitter, google plus or email. Similarly, the print option makes the printing of clipped and selected annotations printing accessible easily.

![share](https://cloud.githubusercontent.com/assets/8087920/18777877/3d5f009a-8191-11e6-803a-4223e6ae3ce0.png)

Finally, to remove or delete all the clips, clear clip button can be clicked. It removes all the clips from local storage.
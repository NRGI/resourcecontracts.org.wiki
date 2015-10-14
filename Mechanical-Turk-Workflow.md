The following process is suggested based on the existing MTurk workflow. There were several shortcomings which make it difficult to complete the transcriptions for the contracts quickly. 

The current MTurk workflow is as follows (As of Oct 14, 2015)

1. User decides whether the pdf needs manual transcription or not.
2. User sends the pdf to the MTurk.
3. System creates task for each page of the page in the Mturk
4. Workers accepts the task and begins transcribing the text
5. System checks once a day how many tasks are completed, if completed pulls those transcribed text in the system and sends email to the user reminding the user to review and take action (approve/reject) on the text.
6. Once all the pages are approved, the user clicks button to send the text back to the system. Now the contract text is displayed in the subsite.
7. If the user rejects the task, the system automatically re-creates the task and cycle continues. 

The proposed workflow to make the process more responsive

1. User decides whether the pdf needs manual transcription or not.
2. User sends the pdf to the MTurk.
3. System creates task for each page of the page in the Mturk
4. Workers accepts the task and begins transcribing the text
5. System checks once a day how many tasks are completed, if completed pulls those transcribed text in the system and sends email to the user reminding the user to review and take action (approve/reject) on the text.
6. System checks whether the task are 10 days old or not, if the tasks are 10 days old, it rejects the existing incomplete tasks and re-creates new task again for the given pdf page.
6. Once all the pages are approved, the user clicks button to send the text back to the system. Now the contract text is displayed in the subsite.
7. If the user rejects the task, the system automatically re-creates the task and cycle continues. 
8. The user can any time re-creates the pending task after 4-5 days, if the user thinks that some worker is holding all the tasks.

More improvements

1. The contract list page shows when the contract is sent to Mturk, so it gives the idea about how many days it has been since the contract is sent to MTurk. It also shows the name of the uploader who sent the contract to Mturk.
2. The task list page show the the time when the task is created and the worker id who completed the task (if the task is completed). Need to see if we could pull information about the worker who has accepted the task but not submitted yet. 
3. There will be page with the list of all the completed tasks but not yet approved. Right now we don't have that view and we need to manually check each contract if there are any remaining tasks to take the action on. 
4. The contract list page shows the tasks that have been completed but action not taken yet and if there are any such numbers, that will get highlighted. 




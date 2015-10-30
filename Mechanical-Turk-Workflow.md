The following process is suggested based on the existing MTurk workflow. There were several shortcomings which make it difficult to complete the transcriptions for the contracts quickly. 

See flow [here](https://docs.google.com/drawings/d/1hD2fSWYq-6J_hVmF7mIfZRARSUXAD5Ub4tgGWRQ8g10/edit)

## Current MTurk workflow

(As of Oct 14, 2015)

1. User decides whether the pdf needs manual transcription or not.
2. User sends the pdf to the MTurk.
3. System creates task for each page of the page in the Mturk
4. Workers accepts the task and begins transcribing the text
5. System checks once a day how many tasks are completed, if completed pulls those transcribed text in the system and sends email to the user reminding the user to review and take action (approve/reject) on the text.
6. Once all the pages are approved, the user clicks button to send the text back to the system. Now the contract text is displayed in the subsite.
7. If the user rejects the task, the system automatically re-creates the task and cycle continues. 

## Proposed workflow

1. User decides whether the pdf needs manual transcription or not.
2. User sends the pdf to the MTurk.
3. System creates task for each page of the page in the Mturk
4. Workers accepts the task and begins transcribing the text
5. System checks once a day how many tasks are completed, if completed pulls those transcribed text in the system and sends email to the user reminding the user to review and take action (approve/reject) on the text.
6. [**new**] System checks whether the task are 10 days old or not, if the tasks are 10 days old, it rejects the existing incomplete tasks and re-creates new task again for the given pdf page. 
7. Once all the pages are approved, the user clicks button to send the text back to the system. Now the contract text is displayed in the subsite.
8. If the user rejects the task, the system automatically re-creates the task and cycle continues. 
9. [**new**] The user can any time re-creates the pending task after 4-5 days, if the user thinks that some worker is holding all the tasks. 

### More improvements in specific pages

1. "Contracts Sent to Mturk" page
 * The contract list page will show when the contract is sent to Mturk, so it gives the idea about how many days it has been since the contract is sent to MTurk. 
 * It will show the name of the uploader who sent the contract to Mturk, which can be seen now in the Activity Logs only.
 * It will show the tasks that have been completed but action not taken yet and if there are any such numbers, that will get highlighted.
 * It will show the contract category (RC or OLC) for the researchers to review the MTurk pages quickly. Could be included as a part of filter options as well.
2. "Contract Task list" page
 * The task list page will show the the time when each task is created and the worker id who completed the task (if the task is completed). Need to see if we could pull information about the worker who has accepted the task but not submitted yet.
 * Worker id is clickable and will show all the tasks that the worker has completed and time. (later we could see if we could whitelist this worker and auto-approve the task once it completed by that particular worker)
3. (**new**) "All Tasks" page with filter by task status option
 * There will be page with the list of all tasks in chronological order. In default view, it will show the tasks that are completed but not yet approved. Right now we don't have that view and we need to manually check each contract if there are any remaining tasks to take the action on. This should expedite the approval process. Ideally there should be 0 tasks left on any day. 
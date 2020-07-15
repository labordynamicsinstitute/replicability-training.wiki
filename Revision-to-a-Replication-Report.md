Some pre-publications require revisions from the authors. We will try to assign these revisions to the replicator for the original submission whenever possible.

## Generic Guidance
- Most revisions will not take you much time, so please try to process them quickly!
- Revisions do not require you to repeat all of the same steps as the original replication (see below).
- **Do not create a new Bitbucket repo**. You will overwrite the original repo (the original contents will still be available -- this is why we use version control software like Bitbucket!)

## Steps for processing revisions
1. Identify the previous location of the data (openICPSR ID) and of the (modified) code and report (on Bitbucket). Fill in the relevant fields of the Jira issue
1. Read the report attached to the original issue. Note all of the [REQUIRED] tags.
   - In some cases, you will only need to check certain things
   - In other cases, you might need to run code again. This may happen if the earlier code was buggy, or if programs were missing and thus not run.
2. Download the updated openICPSR deposit and commit the materials to the **same Bitbucket repo as the original replication.**
   - Example: if AEAREP-250 is a revision of AEAREP-123, then download the entire openICPSR deposit and commit it to the `aearep-123` repo on Bitbucket.
   - Overwrite any files, if requested. Pay attention to any files that might have been deleted (you will have to `git rm` them)
   - Your commit message should mention that these are revised materials.
   - Also replace the manuscript ("PDF_Proof.pdf") and README that are part of the repo with the latest version. 
   - If the revision does not include changes to the code, data, figures, tables, or README, then proceed to Revision Report
3. IF CODE NEEDS TO BE RUN: Run the code again, following the same steps as the original replication.
   - If parts of the code take a long time to run and the [REQUIRED] changes do not involve those parts, then do not run that part of the code.
   - **Be careful!** Sometimes the code will produce intermediate outputs along the way that may be needed later on. So if you skip parts of the code and cannot replicate the result(s), go back and check to see if you actually need to run all of the code.
4. You **do not** need to re-verify tables/figures that were successfully replicated the first time *unless* the new code also affects them.
   - For example, if `table1.do` ran fine the first time round, and only `table9.do` had a bug, only run `table9.do`.
   - The original REPLICATION.md is a contract: if the authors fix what we ask them to fix, then they have completed their part of the agreement.

## Revision Report
- The report for the revision should be written the same REPLICATION.md file (do not change the file name!)
- It should be short and to the point: did the authors fix the [REQUIRED] changes?
- Delete the `Summary`  part of the report.
- Delete any parts of the report template that are no longer relevant:
   - If no code changes were [REQUIRED], then delete the sections involving code, replication steps, and findings.
   - If code changes were [REQUIRED], then fill out the report as you normally do.
- Go through the items again
  - Replace all [REQUIRED] and [SUGGESTED] tags with "[We REQUESTED]" and "[We SUGGESTED]". 
  - Below each such tag, add a bullet point, starting the paragraph with "Done" if the issue was resolved, or "Not done" if not. Then explain what was done. Example.
```
> [REQUIRED] Do this
```
becomes
```
> [We REQUESTED] Do this
- Done.  Updated replication archive  provides sufficient 
  information in README for constructing the 
  "No Ambiguity" portions of Tables 2-4.
```
or
```
 - Done. Data are now cited in the manuscript.
```
- If the [REQUIRED] revisions were not made, then keep the text from the original report, just adding "- Not done"

- **What about the Classification section?**
   - If you do not need to run their code for the revision, then keep the original classification.
   - If you need to run their code for the revision, then update the classification appropriately.

> KEY: Please be clear. The report should make sense if you read it without having access to the previous report!
- Don't forget to `git add`,`git commit`, and `git push` the new report!
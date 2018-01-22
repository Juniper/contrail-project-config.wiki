This document is a guide to the OpenContrail CI infrastructure. It describes **only the mainline** CI system, driven by Zuul version 3. Older branches are serviced by Zuul 2.5 as the job manager and Jenkins as the build executor.

When you create new change request on OpenContrail Gerrit (https://review.opencontrail.org), Zuul will start executing jobs. The first sign of this is a "Starting jobs" comment from the "Zuul v3 CI" account.

You can see the jobs status on the Zuul dashboard: http://zuulv3.opencontrail.org/ . Search for your change ID and click on the title to expand the list of the running jobs. Finished jobs will show their result on the list.

After the jobs finish, you will get a "Verified" comment from Zuul. It will ba a "+1" if all the voting jobs succeeded or a "-1" if there was a failure. You need to get a "+1" vote to merge your change.

If your change got a "-1" vote, you need to inspect the logs to determine the failure. The link to the logs can be found in the "Build finished" comment or in a job table 

Log structure:
* `ara/` directory - here you can find a HTML-formatted report of the job phases. Failed phases are marked with a red X mark.
* `job-output.txt.gz` - this the full, raw output of the job. It will be automatically uncompressed and displayed in your browser. Please note, that the timestamps in front of every log line are hyperlinks - you can use them to point other people to specific places in the log.
* `zuul-info` - this directory contains various information about the job execution environment: ansible variables, dmesg log, git logs for repositories used in the build etc.
* there are also other directories, specific for particular job types (`unittest-logs`, `sanity-logs`, etc.)
 
If you believe that the job failure is not related to your change (e.g. there was some hardware glitch), you can re-run the test pipeline by placing a "recheck" comment. Every recheck will rebuild all the code from scratch, and also use the latest current target branch state.

Job-to-project assignment is defined in Zuul configuration here:
https://github.com/Juniper/contrail-project-config/blob/master/zuul.d/projects.yaml

For 

## Job types
### Unittests

Example logs: 

### Systests / sanity
This job 
Example logs: 

### WebUI unittests

Example logs: 

## CI pipelines
### Check pipeline
This is the main testing pipeline used to verify changes. It is triggered on every change/patchset submission and it also runs when you send a "recheck" comment.

### Gate pipeline
This pipeline fires when the review got all the required votes, this means:
* `Code-Review +2` (and no `Code-Review -2`)
* `Approved +1`
* `Verified +1`
When the change successfully passes this pipeline, it is automatically merged by Zuul.
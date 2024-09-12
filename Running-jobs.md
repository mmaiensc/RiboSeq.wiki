1. From the Dashboard, choose `Jobs > Job Composer`.
1. Choose `New Job > From Specified Path`
    * Under `Source path`, enter the base folder of our template jobs: `/projects/psci_shura_chi/riboseq/RiboSeq/slurm_scripts`
    * Under `Script name`, enter the name of the job script you want to use (e.g., `ribo_processing_job.sh`).
    * You can optionally put a new new in the `Name` field, which will rename the job script when making a copy.
    * Save.
1. Edit the script for the new data. On the right-hand panel (under `Job Details`), scroll all the way down to find the `Open Editor` button. This will open a new window.
    * Note the comments in the script (lines starting with `#`), in particular `EDIT BELOW HERE TO CHANGE SETTINGS` and, farther down, `STOP EDITING`.
         * Edit the non-comment lines as appropriate for your data set.
         * Editing other parts of the script may cause it to fail.
    * When editing the parameters, change the part that comes after the `=`, making sure to leave the results in quotes.
    * Change `DATADIR` to match the path to your new data set.
         * You can copy-paste this from the File Explorer (where you uploaded the data). Click the `Copy path` button on that page.
    * Change other parameters as appropriate to indicate the file names of the input data, reference database files, output prefix/file, and optional parameters.
    * See specific [help](https://github.com/mmaiensc/RiboSeq/wiki#analysis-script-help) pages for more details.
    * When done, click `Save` (top left) and close the window. Saved changes should be reflected in the script view on the `Jobs` page.
1. Click `Submit` to submit the job to the queue.
    * You can monitor the job status from the `Jobs` page.
    * After the job completes, there will be a `.log`. file matching your output file prefix. Check for script messages and errors in that file (Using the File Explorer in OpenOnDemand).

To run another job on the results of the first (e.g., generating a master file after running the ribo-seq processing), repeat the above steps for the second job script.

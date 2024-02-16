You can extract all files from a tar archive with the following command (in Linux or Mac OS):

```
tar -xf archive.tar.gz
```

Or extract specific files using:

```
tar -xf archive.tar.gz filename
```

Or use the notes/script below to extract specific files of choice using the wrapper script.

## Basic setup

Use the `extract_from_tar_job.sh` script to extract specific files from a tar archive.

Change parameter values between the `EDIT BELOW HERE` and `STOP EDITING` lines based on the requirements of your job. Do not change the parameter name, but do change the value that comes after. Ensure the results are all enclosed in quotes.

## Outputs

It creates one output, the file requested from the tar archive.

## Required settings

Parameter names to edit:

**TAR** Tar archive to extract from.

**WANTED_FILE** The name of the file to extract. If you're looking at data from the ribo-seq or rna-seq pipelines, consult your manifest file for a list of the file names contained within each tar archive.

**OUTPUT_NAME** The name to give the file when it is extracted.
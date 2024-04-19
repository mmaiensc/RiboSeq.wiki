## Uploading from the OOD website

1. From the Dashboard, choose `Files > Home Directory` and navigate to the folder of interest, or make a new folder with the `New Dir` button on top.
    * Mankin lab projects recommended: `psci_shura_link`, then `riboseq` or your username, then choose an existing project or make a new folder.
    * This will store data and results in a lab space, rather than in your home directory. Storing data in a lab space is recommended, as home directories should not be used to store large files.
1. Click the `Upload` botton on top and choose the files you'd like to upload from your computer.

## Upload by SFTP

This option may work better for large uploads. The notes below are for CyberDuck [[https://cyberduck.io]], but any SFTP client will work.

**Ensure that you have set up two-factor authentication.**

1. Click `Open Connection` at the top. In that dialog:
    * Change the dropdown menu to `STFP (SSH File Transfer Protocol)`.
    * In `Server`, enter `lakeshore.acer.uic.edu`
    * Enter your UIC netid for `Username`, and your UIC password for `Password`.
    * If an "Unknown fingerprint" message pops up, say `Allow` (you can check `Always` so it doesn't prompt you in the future).
    * Follow the prompts to provide your two-factor authentication (e.g., Duo Push)
1. After you log in, CyberDuck will show the files and folders on LakeShore, starting in your home folder. Navigate to the folder of interest (same as step 1 at top).
    * You can make a new folder from the `File` menu.
1. Drag and drop files from your desktop to the folder to upload. You will be prompted again for the two-factor authentication.

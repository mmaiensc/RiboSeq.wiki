## Uploading from the OOD website

1. From the Dashboard at [[https://ood.acer.uic.edu/]], choose `Files > Home Directory` and navigate to the folder of interest, or make a new folder with the `New Dir` button on top.
1. Click the `Upload` botton on top and choose the files you'd like to upload from your computer.

## Upload by SFTP

This option may work better for large uploads. The notes below are for CyberDuck [[https://cyberduck.io]], but any SFTP client will work.

**Ensure that you have set up two-factor authentication.**

1. Click `Open Connection` at the top. In that dialog:
    * Change the dropdown menu to `STFP (SSH File Transfer Protocol)`.
    * In `Server`, enter `login-1.saber.acer.uic.edu`
    * Enter your UIC netid for `Username`, and your UIC password for `Password`.
    * If an "Unknown fingerprint" message pops up, say `Allow` (you can check `Always` so it doesn't prompt you in the future).
    * Follow the prompts to provide your two-factor authentication (e.g., Duo Push)
1. After you log in, CyberDuck will show the files and folders on Saber, starting in your home folder. Navigate to the folder of interest. 
    * You can make a new folder from the `File` menu.
1. Drag and drop files from your desktop to the folder to upload. You will be prompted again for the two-factor authentication.

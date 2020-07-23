The releases are summarized below based on build date. Unless otherwise noted, docker images for `bitnobi-jupyter` and `bitnobi-mongodb` remain unchanged.

To check the build version of Bitnobi that you are currently using:
* Log into your Bitnobi UI as any user.
* Click on the user icon in the upper right hand corner of the UI and select About App. This will pop up a dialog box with version details.

***

**Friday July 14, 2020; FE 0.3.5; BE 0.5.6**
* Cherry picked improvements from replica-analytics branch:
  * workflow canvas Select element extended with a new query builder. Added logic for AND and OR grouping as well an IN and NOT IN operations. 
  * Improved horizontal scrolling in Preview pane and set minimum column width to 15 characters.
  * the workflow canvas Importer element was rewritten to allow selecting column datatypes. If user has existing workflows using previous Importer implementation, at edit time the user will be prompted to re-import the .CSV file. This is due to restructuring of `External` directory layout.
  * Data Transfer (download) of .CSV was modified to create a file with the name `<export name><export description>.csv` in your browser downloads directory.
  * `External` directory restructured. migration required when moving from previous version by running `./migrate-bitnobi-be.sh`

**Friday June 25, 2020; FE 0.3.4; BE 0.5.5**
* 
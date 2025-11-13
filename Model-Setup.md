## Requirements

The SCOG Model with a 2022 base year was developed in PTV Visum 2024 and requires a license and computer capable of running that software.

The model was built and tested on a server running Windows Server 2016 with 2x Intel Xeon E5-2690 2.60 GHz processors and 128 GB RAM. This machine calculates a model scenario in about 2.5 minutes.

## Downloading the Model

The model is maintained by RSG in a public [GitHub repository](https://github.com/RSGInc/scog_model) which allows for multiple developers to work on the project simultaneously and roll back to a previous working version.

To keep track of your local changes and allow pushing your changes back to GitHub, we reccomend using [GitHub Desktop](https://desktop.github.com/download/) software.

### Cloning the Repository

[[/images/GitHub-Clone.png | Screenshot of GitHub Desktop while Cloning a repository]]

After installing and launching the software, click **File** then **Clone Repository**. Either search for "scog_model" or click on URL and paste the repository URL `https://github.com/RSGInc/scog_model/` into the text box. Choose a location for the files on your PC and click Clone. The files will download and Git will start tracking added, changed, and removed files.

After cloning, users will have a clean version of the repository with no local changes.

[[/images/GitHub-fetch.png | Screenshot of GitHub Desktop after cloning with no updates]]

With GitHub Desktop, you may see new changes available in the repository next to **Pull origin** box. "Pulling" will download and apply these updates to your local files.

### Static File Download

If not using GitHub, the static model files are available as a zip file from the [Releases page](https://github.com/RSGInc/scog_model/releases) (latest stable version used for deliverables) or from the repository home page by clicking on the green Code button, then Download ZIP (this downloads the latest version).

[[/images/GitHub-Download.png | Screenshot of GitHub website downloading latest code ZIP]]

## Folder Structure

The `1-Inputs_Preparation` folder contains Python notebooks used to process survey and Replica data and obtain Census data. 

`SCOG_Model_2022` contains the model itself and follows Visum's project layout. Some of these folders are created by the PTV Visum software and may not be included in the initial download.

| File/Folder | Purpose |
|--|--|
| :file_folder: Backups | Visum version file backups |
| :file_folder: Comparisons | Visum |
| :file_folder: GlobalLayouts | Visum layout files |
| :file_folder: GridLayouts | Visum layout files |
| :file_folder: Modifications | Visum modification files|
| :file_folder: Outputs | Empty folder for script outputs |
| :file_folder: Procedures | Visum procedure sequences |
| :file_folder: Scenarios | Visum folder created to store calculated results |
| :file_folder: SharedData | Custom Scripts and [Model Parameters](/Model-Parameters) |
| :file_folder: Temp | Visum temporary files |
|SCOG_Model_2022.vpdb | Visum project database |
|SCOG_Model_2022.vpdbx | Visum Project file |
|SCOG_Model_2022Base.ver | Visum Base version file (do not edit) |
|VISUMProject.pfd | Visum project settings|

Double-click **SCOG_Model_2022.vpdbx** to launch the Visum project. Users should avoid opening or editing the base version file (SCOG_Model_2022Base.ver) as this can corrupt the project.
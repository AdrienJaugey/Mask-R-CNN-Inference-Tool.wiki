An inference notebook is available in the root directory of the repository. You can run it locally or through Google Colaboratory without any major modifications of the script.

# Requirements
At that time, you will at least need the following resources to run the inference notebook : 
* A weights file (`.h5`);
* An image to start an inference.
To get performance metrics for an image, you will also need an annotations file (see [Supported formats](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/wiki/Annotations-format-compatibility#supported-formats)) having the same name as the image

# Google Colaboratory additional requirements
To run the notebook on Google Colaboratory, you will need a google account and uploading the required files somewhere in your Google Drive folder.

## Getting the files easily without upload
You can get the files directly in your Google Drive folder without having to upload it, you will need to know someone that can add you (with a Google Account, not an access link) to a Google Drive folder containing the wanted files and give you edit permissions. 

1. Once you have access to the folder, make a copy of the wanted file (for example, the weights file as it is quite heavy). _Be sure that the person has **paused** its syncing client if it has **Backup and Sync from Google** installed on a running computer_.

2. Right-click on the copy and move it to your personal Google Drive folder. _Once it is done, the other person can reactivate the syncing client if needed._

3. You can rename the file that is in your Google Drive and use it with the notebook from now on.

4. Repeat steps 1 to 3 for each file or folder you have to get.

## Local usage requirements
You will need a compatible python environment to use the notebook. Having a GPU that can run AI easily is strongly recommended.

The development and training environment was the following :
* Python 3.5
* CUDA 9.0 (required?)
* cuDNN 7.0 (required?)
* tensorflow==1.7.0
* tensorflow-gpu==1.7.0
* keras==2.1.6
* scipy==1.1.0 (required?)
* jupyter

Installation Guide will come later.

# Configuration of the notebook
## Google Colaboratory
A few variables have to be set in order to be able to run the notebook on Google Colaboratory. These are essentially paths to the needed files in Google Drive.

### Connecting to Google Drive cell
You can do this during the first execution, after completing all other configurations.  
The first time this cell runs, a link will be prompted to allow Google Colaboratory to access your Google Drive folders. Follow the link, choose the account containing the required files (at least the weights file) and accept. Then copy the given link to the input text field under the first link you followed.

### Retrieving your image(s) cell
In this cell, you just have to choose the way you want to import your image(s) (and annotations files). Use the dropdown list on the right to choose if you want to upload directly the file(s) or if you want to import it/them from a Google Drive folder.

### By copy from Google Drive cell
If you chose to get the file(s) from Google Drive, you may have to customize variables of this cell.
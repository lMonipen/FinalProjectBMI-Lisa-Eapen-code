Note: This file is to explain the purpose of different folders and files within this project.

### Project Notebook

This is the main file where all model training and data collection took place.

### Images

This folder includes all the images used during the experiment. Some of the images are alter multiple times during the
program, so many inbetween images are not included to save storage. Due to the size of this folder, this file was compressed for
storage and uploaded to google drive. To access the images download the zip file from Drive and unzip the folder for all of the images.

Link: https://drive.google.com/file/d/1z2TAiKaAk7LV8pHf_wmM8fnEKGLZM1Rv/view?usp=sharing

Images include:

- dct_Images: These images are resized and cropped down in preperation for DCT feature extraction. All images here are in one of the three datasets
- enhanced_IMAGES: These images are the final "enhanced images" that are used to develop the final model. All images here are in one of the three datasets
- IMAGES: These are the raw images that have been data augmented to include some flipped and brigtened images of more severe DR cases
- IMAGES_ORIG: These are the original images downloaded from the zip files from the database. No data augemenation or manipulation has occurred in this folder.
- results_calculation_images: These images were manipulated multiple times to reproduce metrics and graphs for the final project report.
- IMAGES.zip.00\*: These are the zip files downloaded from the MESSIDOR-2 DR database website.

### Graphs

This folder includes all of the graphs used in the final project report

### CSV files

The messidor_data.csv files were downloaded along with the images from the MESSIDOR-2 DR database website. These files contain the labels
for all the images and the left and right eyeball pairings (not used during experimentation).

### Testing assets

This folder is a mini version of the bigger project that includes 1-2 images used for testing smaller chunks of the codes implementation.

# 1. Adding new content to Climate from Space application 
## 1.1.Introduction

Currently, all content is uploaded via the [storymapper interface](https://europe-west3-esa-climate-from-space.cloudfunctions.net/storyMapper). Storymapper is a service especially developed for CfS purposes (i.e. a single GCP Cloud Function) that takes a spreadsheet file and a story id and transforms it into a valid story json file. 
The spreadsheet files where the content is managed in, are available on the CSKE SharePoint. The files are not available for the public in order to avoid unwanted editing by non-specialists or unauthorised persons.

When a file is added to the storymapper, an automatic Pull Request (PR) is created to the [esa-climate-from-space](https://github.com/ubilabs/esa-climate-from-space/) repository. This PR checks in files containing the added content in a standardized format. 
One file for each story or data layer and language will be added. When the PR is merged into the repository, the final files are uploaded to the current story folder or data layer folder on CfS cloud storage. 
<img width="1464" alt="Screenshot 2025-01-21 at 15 14 05" src="https://github.com/user-attachments/assets/c558b5a6-14cf-4d95-8b7a-9f43381c22e5" />

## 1.2 Creating and updating stories and story content
### 1.2.1 Structured Sheet for story content
Each story's content will be managed in a structured sheet stored on the CSKE SharePoint and available for partners within the consortium.
Each story has a unique story ID, fields for the title, and body text. For image captions and all text-based information that makes the story. Images and other assets have columns where references to a certain asset are listed.
### 1.2.2 Story Mapper for uploading a story 

The Story Mapper provides multiple options for uploading content as indicated in the screenshot above.

#### 1.2.2.1 Story Sheet

Option Story Sheet uploads a sheet from CSKE SharePoint, transforms it into JSON format and stores it to `esa-cfs-storage` Google Cloud Storage bucket. Story mapper only replaces the content of an existing story, which needs to be selected before performing the upload. To create a new story it needs to be added the codebase manually and uploaded using `upload-stories` npm script.

#### 1.2.2.1 Assets Zip

Option Assets Zip uploads a ZIP-file containing assets for stories. Asset files are e.g. images, videos and caption files for videos. The uploaded Zip-file is extracted by the Cloud Function and its content is uploaded to the folder of the selected story id on `esa-cfs-storage` Google Cloud Storage bucket.

## 1.2 Adding new data layers
### 1.2.1 Layers Sheet
The above-described story mapper also supports uploading a layers spreadsheet file to edit names and descriptions of dataset layers. The layers spreadsheet is a structured sheet stored on the CSKE SharePoint. It contains an ID, type, name, short name, usage info, and a description in multiple languages for each data layer shown in the Climate From Space application. All layers uploaded with the layers spreadsheet will be stored in JSON format to the `esa-cfs-storage` Google Cloud Storage bucket and available to the latest deployed development version of Climate From Space.

### 1.2.2 Layer Data

The data shown by the dataset layers needs to be preprocessed using the image processing pipeline, which was developed for this use case. A documentation explaining how to use the pipeline can be found [here](https://github.com/ubilabs/esa-climate-from-space/blob/master/pipeline/README.md). The pipeline generates raster image tiles for the layer of the given ID and stores them in the `esa-cfs-tiles` Google Cloud Storage bucket. Layer data is referenced to layers created by layers spreadsheet by ID and can be updated individually for each version of Climate From Space.
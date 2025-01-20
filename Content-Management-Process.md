# 1. Adding new stories via storymapper 
## 1.1.Introduction

Currently, stories are uploaded via the storymapper interface. Storymapper is a service (i.e. a single GCP Cloud Function) which takes a spreadsheet file and a story id and transforms it into a valid story json file. When a file is added to the storymapper, an automatic Pull Request (PR) is created to the [esa-climate-from-space](https://github.com/ubilabs/esa-climate-from-space/) repository. This PR checks in files containing the added content in a standardized format. There will be one file for each story and language added. When the PR is merged into the repository,  the final files are uploaded to the current story folder on cloud storage. 

## 1.2 Process of creating, updating stories and story content
### 1.2.1 Structured Sheet for story content
Each story's content will be managed in a structured sheet stored on the CSKE SharePoint and available for partners within the consortium.
Each story has a unique story ID, fields for the title and body text. For image captions and all text-based information that makes the story. Images and other assets have columns where references to the certain asset is listed.
### 1.2.2 Story Mapper for uploading a story 

The Story Mapper provides multiple options for uploading content.

#### 1.2.2.1 Story Sheet

Option Story Sheet uploads a sheet from CSKE SharePoint, transforms it into JSON format and stores it to `esa-cfs-storage` Google Cloud Storage bucket. Story mapper only replaces the content of an existing story, which needs to be selected before performing the upload. To create a new story it needs to be added the codebase manually and uploaded using `upload-stories` npm script.

#### 1.2.2.1 Assets Zip

Option Assets Zip uploads a ZIP-file containing assets for stories. Asset files are e.g. images, videos and caption files for videos. The uploaded Zip-file is extracted by the Cloud Function and its content is uploaded to the folder of the selected story id on `esa-cfs-storage` Google Cloud Storage bucket.

# 2. Adding new data layers
## 2.1 Layers Sheet
The above described story mapper also supports uploading a layers spreadsheet file to edit names and descriptions of dataset layers. The layers spreadsheet is a structured sheet stored on the CSKE SharePoint. It contains an id, type, name, short name, usage info and a description in multiple languages for each data layer shown in Climate From Space application. All layers uploaded with the layers spreadsheet will be stored in JSON format to `esa-cfs-storage` Google Cloud Storage bucket and available to latest deployed development version of Climate From Space.

## 2.2 Layer Data

The data shown by the dataset layers needs to be preprocessed using the image processing pipeline, which was developed for this use case. A documentation explaining how to use the pipeline can be found [here](https://github.com/ubilabs/esa-climate-from-space/blob/master/pipeline/README.md). The pipeline generates raster images tiles for the layer of given id and stores them to `esa-cfs-tiles` Google Cloud Storage bucket. Layer data is referenced to layers created by layers spreadsheet by id and can be updated individually for each version of Climate From Space.
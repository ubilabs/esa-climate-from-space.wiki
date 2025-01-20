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

Option Story Sheet uploads a sheet from CSKE SharePoint, transforms it into JSON format and stores it to `esa-cfs-storage` Google Cloud Storage bucket. Story mapper only replaces the content of an existing story, which needs to be selected before performing the upload. To create a new story, it needs to be added the codebase manually.

#### 1.2.2.1 Assets Zip

Option Assets Zip uploads a ZIP-file containing assets for stories. Asset files are e.g. images, videos and caption files for videos. The uploaded Zip-file is extracted by the Cloud Function and its content is uploaded to the folder of the selected story id on `esa-cfs-storage` Google Cloud Storage bucket.

# 2. Adding new data layers
## 2.1 Introduction
The above described story mapper also supports uploading an asset zip file for a layers spreadsheet file to edit names and descriptions of dataset layers.

## 2.2 Process of creating, updating data layers and their descriptions
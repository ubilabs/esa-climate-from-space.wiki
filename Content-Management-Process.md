# 1. Adding new stories via storymapper 
## 1.1.Introduction

Currently, stories are uploaded via the storymapper interface. Storymapper is a service (i.e. a single GCP Cloud Function) which takes a spreadsheet file and a story id and transforms it into a valid story json file. When a file is added to the storymapper, an automatic Pull Request (PR) is created to the [esa-climate-from-space](https://github.com/ubilabs/esa-climate-from-space/) repository. This PR checks in files containing the added content in a standardized format. There will be one file for each story and language added. When the PR is merged into the repository,  the final files are uploaded to the current story folder on cloud storage. 

## 1.2 Process of creating, updating stories and story content
### 1.2.1 Structured Sheet for story content
Each story's content will be managed in a structured sheet stored on the CSKE SharePoint and available for partners within the consortium.
Each story has a unique story ID, fields for the title and body text. For image captions and all text-based information that makes the story. Images and other assets have columns where references to the certain asset is listed.
### 1.2.2 Story Mapper for uploading a story 


# 2. Adding new data layers
## 2.1 Introduction
The mapper also supports uploading an asset zip file with for stories and uploading a layers spreadsheet file to edit names and descriptions of dataset layers.

## 2.2 Process of creating, updating data layers and their descriptions
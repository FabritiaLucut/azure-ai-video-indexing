# AI-Based Video Content Indexing – Microsoft Azure

## Project Overview

This academic team project focuses on transforming video content into structured and searchable data using Microsoft Azure cloud services.

The main objective is to extract video insights, including speech transcripts, scenes and labels, to help users identify relevant moments in video content without manually watching entire videos.

## Technologies Used

- Microsoft Azure
- Azure Data Lake Storage Gen2
- Azure AI Video Indexer
- Azure Data Factory
- Mapping Data Flows
- Azure SQL Database
- SQL
- JSON and CSV

## System Architecture

The project combines cloud storage, AI-based video analysis, data transformation and relational database storage.

- Azure Data Lake Storage Gen2 stores video files, catalog metadata and JSON insights.
- Azure AI Video Indexer extracts scenes, transcripts and labels.
- Azure Data Factory processes and transforms the extracted data.
- Azure SQL Database stores structured information for further analysis and querying.

## Current Implementation

- Configuration of Azure cloud resources
- Storage of five MP4 video files and a CSV catalog
- Import of catalog metadata into Azure SQL Database
- Duplicate prevention using the Upsert operation
- AI-based indexing of the first video
- Export and processing of JSON insights
- Transformation and storage of scene data in Azure SQL Database

## Current Results

The initial video indexing generated:

- 11 scenes
- 27 transcription entries
- 31 labels
- 28 shots

All 11 detected scenes were successfully stored in Azure SQL Database.

Video indexing and JSON transfer are currently performed manually.

## Future Development

- Automation of the video indexing workflow
- Processing of the remaining video files
- Integration of transcripts and labels into the SQL database
- Implementation of keyword-based video search
- Evaluation of indexing quality, processing time and costs

## Project Status

Ongoing academic team project (2026–2027).

Initial implementation completed. Further development is planned for the next project stage.

## Academic Context

Technical University of Cluj-Napoca

Faculty of Electronics, Telecommunications and Information Technology

Master's Degree – Technologies, Systems and Applications for e-Activities

Course: Cloud Data Engineering

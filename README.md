# AI-Based Video Content Indexing – Microsoft Azure

## Project Overview

This academic team project focuses on transforming video content into structured and searchable data using Microsoft Azure cloud services.

The main objective is to extract video insights, including speech transcripts, scenes, keywords and visual labels, to help users identify relevant moments in video content without manually watching entire videos.

## Project Objectives

- Extract relevant information from video content using AI services.
- Process and transform unstructured JSON data.
- Store structured information in a relational database.
- Enable efficient video content retrieval.
- Evaluate processing performance, indexing quality and cloud costs.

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

The system combines cloud storage, AI-based video analysis, data transformation and relational database storage.

![System Architecture](screenshots/architecture.png)

- Azure Data Lake Storage Gen2 stores video files, catalog metadata and JSON insights.
- Azure AI Video Indexer extracts scenes, transcripts, keywords and visual labels.
- Azure Data Factory processes and transforms the extracted data.
- Azure SQL Database stores structured information for further analysis and querying.

## Current Implementation

### 1. Data Storage and Catalog Integration

- Configuration of Azure cloud resources.
- Storage of five MP4 video files and a CSV catalog.
- Import of catalog metadata into Azure SQL Database.
- Duplicate prevention using the Upsert operation.

### 2. AI-Based Video Indexing

Azure AI Video Indexer was used to analyze the first video and automatically extract relevant information.

#### Keywords and Visual Labels

Automatically extracted keywords and visual labels describing the video content.

![Keywords and Labels](screenshots/video_labels.png)

#### Speech Transcription

Automatically generated speech transcription with timestamps.

![Video Transcription](screenshots/video_transcription.png)

### 3. Data Processing and Transformation

Azure Data Factory Mapping Data Flows were used to process the exported JSON file, flatten nested data structures, extract scene information and convert timestamps.

![Mapping Data Flow](screenshots/mapping_data_flow.png)

### 4. Database Integration

The processed scene data was stored in Azure SQL Database.

The SQL query below confirms the successful storage of all 11 detected scenes.

![SQL Results](screenshots/sql_results.png)

## Current Results

The initial video indexing generated:

- 11 scenes
- 27 transcription entries
- 15 keywords displayed in Azure AI Video Indexer
- Visual labels describing the video content
- 28 shots

All 11 detected scenes were successfully processed and stored in Azure SQL Database.

Video indexing and JSON transfer are currently performed manually.

## Future Development

- Automation of the video indexing workflow.
- Processing of the remaining video files.
- Integration of transcripts and labels into the SQL database.
- Implementation of keyword-based video search.
- Evaluation of indexing quality using Precision, Recall and F1-score.
- Analysis of processing time and cloud resource costs.

## Project Status

**Ongoing Academic Team Project (2026–2027)**

The initial implementation (E1) has been completed.

Further development, workflow automation and performance evaluation are planned for the next project stage (E2).

## Academic Context

- Technical University of Cluj-Napoca
- Faculty of Electronics, Telecommunications and Information Technology
- Master's Degree – Technologies, Systems and Applications for e-Activities
- Course: Cloud Data Engineering

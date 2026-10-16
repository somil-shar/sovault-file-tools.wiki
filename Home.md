# SoVault Technical Documentation

Welcome to the official documentation for SoVault! This guide provides an end-to-end overview of the application architecture, privacy model, setup steps, and tool implementations.

---

## Overview

SoVault is a client-side document and image management application hosted on Netlify. It offers a variety of PDF and file manipulation capabilities without requiring backend processing, external data transmission, or tracking scripts.

---

## Key Technical Features

* **Complete Client-Side Processing:** File operations take place strictly within the client browser using modern web engines.
* **Zero Telemetry:** No user activity tracking, analytics scripts, or backend logging mechanisms are present.
* **Memory-Based Lifetime:** Uploaded document data resides temporarily in system RAM and is automatically cleared upon tab closure or page refresh.
* **Offline Usability:** Once the web resources are loaded, the tools remain capable of functioning without active network connectivity.

---

## Local Development Setup

Setting up the project on a local workstation requires minimal configuration due to the serverless architecture.

### Requirements

* A modern standard web browser (such as Chrome, Firefox, Safari, or Edge).
* A local static web server utility (like VS Code Live Server extension or Python HTTP module).

### Step-by-Step Instructions

1. **Clone the repository:**
   `git clone https://github.com/somil-shar/sovault-file-tools.git`

2. **Navigate into the project directory:**
   `cd sovault-file-tools`

3. **Switch to the source code branch:**
   `git checkout code-of-the-project`

4. **Start a local web server:**
   * Using Python: `python -m http.server 8000`
   * Using VS Code: Open the workspace and start Live Server on `index.html`.

5. **Access the application:**
   Open `http://localhost:8000` inside your browser.

---

## Core Tool Implementations

| Tool Name | Core Technology | Functionality Summary |
| :--- | :--- | :--- |
| **PDF Merging** | `PDF-Lib` | Reads multiple PDF array buffers, concatenates pages, and outputs a combined PDF stream. |
| **PDF Splitting** | `PDF-Lib` | Parses target page index ranges and extracts them into standalone PDF instances. |
| **Page Rotation** | `PDF-Lib` | Updates PDF page metadata properties to alter rendering orientation. |
| **PDF to Image** | `PDF.js` + Canvas API | Converts vector PDF page streams into HTML5 Canvas layers to produce image exports. |
| **Image to PDF** | `jsPDF` | Encapsulates raster image buffers into a freshly initialized PDF layout document. |
| **Archiving Utility** | `JSZip` | Bundles output image sets or split documents into compressed ZIP archives for download. |

---

## Repository Structure

The repository uses a dual-branch organizational model:

* **`main` Branch:** Holds project overview documentation, license details, and public metadata.
* **`code-of-the-project` Branch:** Houses the complete source files including markup, styling, client scripts, and local library assets.
# 🖼️ Image Scraping Project Description

This project demonstrates a simple yet effective workflow for **web scraping images from Google search results** using Python. It automates the process of querying Google, extracting image URLs, downloading the images, and preparing the data for further use or storage.

## 🔍 **Project Overview**

The notebook performs an automated image scraping task based on a predefined search query. In the current version, the project is configured to scrape images of **“Virat Kohli”**, but the query can be modified to target any subject.

## 🛠️ **Key Features**

### **1. Web Request & HTML Parsing**

* Uses `requests` to send an HTTP request to Google Images.
* Utilizes `BeautifulSoup` to parse the HTML content and extract image tags.

### **2. Image Extraction**

* Identifies all `<img>` tags from the parsed HTML.
* Filters out unnecessary tags.
* Extracts the image source URLs for downloading.

### **3. Image Downloading**

* Creates a local directory (`images/`) to store the downloaded images.
* Iterates through image URLs and saves the binary image content.
* Stores each image along with metadata in a Python list (`img_data_mongo`) — suitable for future MongoDB insertion.

### **4. Modularity & Reusability**

* The structure allows easy changes to:

  * Search query
  * Target directory
  * Output formatting

---

## 📦 **Libraries Used**

* **requests** – For sending HTTP requests
* **BeautifulSoup (bs4)** – For parsing HTML
* **os** – For file & directory handling
* **urllib.request** – For handling URL-based operations
* **logging** – For debugging support

---

## 📁 **Output**

* Downloaded images saved inside the `/images` folder.
* A list `img_data_mongo` containing dictionaries

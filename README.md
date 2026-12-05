# learn-file-storage-s3-golang-starter (Tubely)

This repository contains my practice work for the Tubely application, built as part of the ["Learn File Servers and CDNs with S3 and CloudFront"](https://www.boot.dev/courses/learn-file-servers-s3-cloudfront-golang) course on [Boot.dev](https://www.boot.dev).

The project gave me hands-on experience with file storage, AWS S3, CloudFront, video processing, and cloud infrastructure.

## What I learned

- File Storage Fundamentals
    - Local File System
    - MIME Types
    - File Upload and Download
    - Temporary File Management
    

- Caching Strategies
    - Browser Caching
    - Cache-Control Headers
    - Cache Invalidation
    - Cache Busting
    

- Object Storage    
    - S3 Buckets and Objects
    - Object Keys
    
- Video Streaming
    - Video Fast Start Processing
    - MP4 and MOOV Atom
    - Adaptive Streaming Fundamentals
    - Multipart Form Lifecycle
    - Video Metadata & Processing Extraction using FFprobe & FFmpeg
    

- Cloud Security
    - AWS IAM Users, Groups, Roles, and Policies 
    - Least Privilege Principle
    - AWS CLI Configuration
    - AWS SDK Credential Management
    - Presigned URLs
    - IP-Based Access Restrictions

- Content Delivery Networks (CDN)
    - CloudFront Fundamentals
    - CDN Caching
    - Cache Invalidation
    - S3 and CloudFront Integration
    

- Distributed Storage Resilience
    - Availability
    - Reliability
    - Durability
    - Data Redundancy
    - Fault Tolerance
    
- Go file handling and system integration

## Quickstart

*This is to be used as a *reference\* in case you need it, you should follow the instructions in the course rather than trying to do everything here.

## 1. Install dependencies

- [Go 1.27.2+](https://go.dev/doc/install)
- `go mod download` to download all dependencies
- [FFMPEG](https://ffmpeg.org/download.html) - both `ffmpeg` and `ffprobe` are required to be in your `PATH`.

```bash
# linux
sudo apt update
sudo apt install ffmpeg

# mac
brew update
brew install ffmpeg
```

- [SQLite 3](https://www.sqlite.org/download.html) only required for you to manually inspect the database.

```bash
# linux
sudo apt update
sudo apt install sqlite3

# mac
brew update
brew install sqlite3
```

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

## 2. Download sample images and videos

```bash
./samplesdownload.sh
# samples/ dir will be created
# with sample images and videos
```

## 3. Configure environment variables

Copy the `.env.example` file to `.env` and fill in the values.

```bash
cp .env.example .env
```

You'll need to update values in the `.env` file to match your configuration, but _you won't need to do anything here until the course tells you to_.

## 3. Run the server

```bash
go run .
```

- You should see a new database file `tubely.db` created in the root directory.
- You should see a new `assets` directory created in the root directory, this is where the images will be stored.
- You should see a link in your console to open the local web page.

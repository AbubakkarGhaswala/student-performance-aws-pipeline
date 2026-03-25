# Student Performance AWS Pipeline

A cloud-based data engineering project that builds an end-to-end ETL pipeline using AWS services to process and analyze student performance data.

## Pipeline Architecture

```
Raw CSV → S3 (Raw Bucket) 
→ AWS Glue Crawler (Schema Detection) 
→ AWS Glue ETL Job (Transform & Clean) 
→ S3 (Clean Bucket - Parquet Format) 
→ AWS Athena (Query & Analyze)
```

## Screenshots

### Glue Visual ETL Pipeline
![Glue ETL Pipeline](screenshots/glue-etl-pipeline.jpeg)

### Glue Job Status
![Glue Job Succeeded](screenshots/glue-job-succeeded.jpeg)

### S3 Parquet Output
![S3 Parquet File](screenshots/s3-parquet-file.jpeg)

### Athena Query Results
![Athena Query Result](screenshots/athena-query-result.jpeg)

## Project Overview

This project builds a fully automated cloud ETL pipeline on AWS that:

- Stores raw student performance data in S3
- Uses Glue Crawler to automatically detect schema
- Transforms and cleans data using Glue Visual ETL
- Stores processed data in Parquet format for efficiency
- Queries clean data directly from S3 using Athena

## Dataset

- 100,000 raw student records
- 84,027 clean records after transformation
- 20 columns including scores, attendance, department, grade

## AWS Services Used

| Service | Purpose |
|---------|---------|
| S3 | Raw and clean data storage |
| AWS Glue Crawler | Automatic schema detection |
| AWS Glue ETL | Data transformation and cleaning |
| AWS Athena | Querying clean data from S3 |
| IAM | Roles and permissions management |

## ETL Transformations Applied

- Filtered out negative score values
- Removed rows with null emails
- Filtered scores outside valid range (0-100)
- Standardized gender categories
- Trimmed whitespace from name columns
- Output stored in Parquet format with Snappy compression

## Athena Queries

```sql
-- Total records after cleaning
SELECT COUNT(*) FROM student_performance_db.student_performance_cleaned;
-- Result: 84,027

-- Students per department
SELECT department, COUNT(*) as total_students
FROM student_performance_db.student_performance_cleaned
GROUP BY department
ORDER BY total_students DESC;

-- Top 5 cities by average attendance
SELECT city, ROUND(AVG(attendance_pct), 2) as avg_attendance
FROM student_performance_db.student_performance_cleaned
GROUP BY city
ORDER BY avg_attendance DESC
LIMIT 5;
```

## Project Structure

```
student-performance-aws-pipeline/
│
├── screenshots/
│   ├── glue-etl-pipeline.jpeg
│   ├── glue-job-succeeded.jpeg
│   ├── s3-parquet-file.jpeg
│   └── athena-query-result.jpeg
│
└── README.md
```

## Region

AWS Region — ap-south-1 (Mumbai)

## Related Project

Local data pipeline version of this project using Pandas and MySQL:
[student-performance-data-pipeline](https://github.com/AbubakkarGhaswala/student-performance-data-pipeline)

## Author

**Abubakkar Ghaswala**
GitHub: [@AbubakkarGhaswala](https://github.com/AbubakkarGhaswala)

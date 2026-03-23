## Data Source

The datasets are stored on AWS S3 and loaded directly into Spark DataFrames.

**S3 Bucket Structure:**

s3://ipl-data-analysis-project/
├── Ball_By_Ball.csv
├── Match.csv
├── Player.csv
├── Player_match.csv
└── Team.csv



Steps to load the data from the AWS bucket
## Loading Data

ball_by_ball_df = spark.read.format("csv") \
    .option("header", "true") \
    .load("s3://ipl-data-analysis-project/Ball_By_Ball.csv")


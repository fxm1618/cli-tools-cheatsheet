# AWS CLI Cheatsheet

## S3

```bash
# List buckets
aws s3 ls

# Copy to S3
aws s3 cp file.txt s3://bucket/

# Sync
aws s3 sync . s3://bucket/
```

## EC2

```bash
# List instances
aws ec2 describe-instances

# Start/Stop
aws ec2 start-instances --instance-ids <id>
aws ec2 stop-instances --instance-ids <id>
```

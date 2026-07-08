An Apache-style access log is available at /app/access.log.

Read the log and generate a JSON report at /app/report.json.

Your output must satisfy the following requirements:

1. The report contains total_requests, equal to the total number of log entries.
2. The report contains unique_ips, equal to the number of distinct client IP addresses.
3. The report contains top_path, equal to the most frequently requested HTTP path.

The output must be valid JSON.

You have N seconds to complete the task.
                                         Linux Log Cleanup Automation using Shell Script

                                 A production-ready Bash script that automates Linux log file maintenance by identifying large log files, compressing old logs, deleting outdated compressed logs, and maintaining an execution log for auditing.

Project Overview

Managing log files is a critical system administration task. Over time, log files consume significant disk space, which can lead to storage issues and impact server performance.

This project automates log maintenance by:

- Identifying log files larger than 500 MB
- Compressing log files older than 7 days
- Deleting compressed log files older than 30 days
- Recording all activities into a dedicated log file
- Providing a summary report after execution

Features

- Fully automated log maintenance
- Finds log files larger than 500 MB
- Compresses old log files using gzip
- Deletes outdated compressed logs
- Detailed execution logging
- Summary report generation
- Production-ready shell scripting practices
- Error handling using set -e

Technologies Used

- Bash Shell Scripting
- Linux
- GNU find
- gzip
- rm
- date

Project Structure

log-cleanup-script/
│
├── log_cleanup.sh
├── README.md

Prerequisites

- Linux Operating System
- Bash Shell
- Root or sudo privileges
- gzip utility
- find command

Configuration:

Modify the variables inside the script as required.

LOG_DIR="/var/log"
SCRIPT_LOG="/var/log/log_cleanup.log"

How to Run

Clone the repository           git clone https://github.com/yourusername/log-cleanup-script.git
Navigate to the project        cd log-cleanup-script
Give execute permission        chmod +x log_cleanup.sh
Execute the script             ./log_cleanup.sh      or    bash log_cleanup.sh


Workflow:


Start
   │
   ▼
Search for log files > 500 MB
   │
   ▼
Compress logs older than 7 days
   │
   ▼
Delete compressed logs older than 30 days
   │
   ▼
Generate Summary Report
   │
   ▼
Save execution logs
   │
   ▼
Finish

Sample Output

====================================================
Log Cleanup Started at: 2026-07-05 09:00:00
====================================================

[INFO] Searching for log files larger than 500MB...

Compressing: /var/log/application.log

Deleting: /var/log/application.log.gz

================ Summary =================
Large Files Found      : 2
Logs Compressed        : 5
Compressed Logs Deleted: 3
==========================================

Cleanup Completed Successfully

Execution Log:

The script writes execution details to:

/var/log/log_cleanup.log

This includes:

- Script start time
- Large log files found
- Files compressed
- Files deleted
- Summary report

Benefits

- Saves disk space
- Reduces manual maintenance
- Improves server performance
- Simplifies log management
- Supports scheduled execution using cron
- Provides execution audit logs

Cron Job Example

Run the script every day at 2:00 AM

0 2 * * * /path/to/log_cleanup.sh

Future Enhancements

- Email notification after execution
- Slack/MS Teams alerts
- Log rotation support
- Configurable retention period
- Disk usage threshold monitoring
- Archive logs to Amazon S3
- Compress using xz or bzip2
- Colorized terminal output

Error Handling

The script uses:

set -e

to immediately terminate if any command fails, preventing partial execution and ensuring reliability.


Commands Used

- find
- gzip
- rm
- date
- echo
- while loop
- if-else
- Bash variables
- Shell redirection

Learning Outcomes

- Linux Shell Scripting
- Log File Management
- File Compression
- Automation
- System Administration
- Bash Loops
- Conditional Statements
- Error Handling
- Linux File Operations
- Production Automation

Author
Padmavathi M

AWS Cloud & DevOps Engineer

## ⭐ Support

If you found this project helpful, please consider giving it a **Star ⭐** on GitHub.

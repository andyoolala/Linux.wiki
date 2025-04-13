✅ Structure Overview
bash
複製
編輯
project/
├── controller.sh       # main controller (this script)
├── jobs/
│   └── my_job.sh       # your custom job logic
🧠 controller.sh
bash
複製
編輯
#!/bin/bash

# ========================================
# Configuration
# ========================================
SCRIPT_NAME=$(basename "$0")
LOG_FILE="./${SCRIPT_NAME%.*}.log"
MAIL_TO="you@example.com"

# ========================================
# Logging
# ========================================
log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $1" | tee -a "$LOG_FILE"
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $1" | tee -a "$LOG_FILE" >&2
}

# ========================================
# Email Alert
# ========================================
send_error_mail() {
    local subject="Script ${SCRIPT_NAME} Failed"
    local message="Script failed at $(date '+%Y-%m-%d %H:%M:%S')\nError: $1"
    echo -e "$message" | mail -s "$subject" "$MAIL_TO"
}

# ========================================
# Usage Help
# ========================================
usage() {
    cat <<EOF
Usage: $SCRIPT_NAME -e <env> -j <job_name> [-d <run_date>] [-h]

Options:
  -e    Environment (dev/test/prod)
  -j    Job script name (without .sh extension, located in ./jobs/)
  -d    Run date (optional, format: YYYY-MM-DD)
  -h    Show help
EOF
    exit 1
}

# ========================================
# Argument Parsing
# ========================================
ENV=""
JOB=""
RUN_DATE=""

while getopts ":e:j:d:h" opt; do
    case $opt in
        e) ENV=$OPTARG ;;
        j) JOB=$OPTARG ;;
        d) RUN_DATE=$OPTARG ;;
        h) usage ;;
        \?) echo "Invalid option: -$OPTARG" >&2; usage ;;
    esac
done

if [[ -z "$ENV" || -z "$JOB" ]]; then
    log_error "Missing required parameters"
    usage
fi

# ========================================
# Main Flow Controller
# ========================================
main() {
    log_info "=== Script started ==="
    log_info "Environment: $ENV"
    log_info "Job: $JOB"
    log_info "Run date: ${RUN_DATE:-today}"

    JOB_PATH="./jobs/${JOB}.sh"

    if [[ ! -f "$JOB_PATH" ]]; then
        log_error "Job script not found: $JOB_PATH"
        send_error_mail "Job script not found: $JOB_PATH"
        exit 1
    fi

    # Source the job script (import)
    source "$JOB_PATH"

    if ! run_job "$ENV" "$RUN_DATE"; then
        log_error "Job script failed"
        send_error_mail "Job script failed"
        exit 1
    fi

    log_info "=== Script completed successfully ==="
}

main "$@"
🧩 jobs/my_job.sh
bash
複製
編輯
#!/bin/bash

run_job() {
    local env="$1"
    local run_date="$2"

    echo "[JOB] Running job in environment: $env, date: ${run_date:-today}"
    
    # Simulate a task
    sleep 1

    # Simulate error (uncomment to test error flow)
    # return 1

    return 0
}
✅ Run it
bash
複製
編輯
chmod +x controller.sh jobs/my_job.sh
./controller.sh -e dev -j my_job -d 2025-04-13
# Unicorn configuration in app

Placement:
/home/rails/config/

    # Set the working application directory
    working_directory "/home/rails"

    # Unicorn PID file location
    pid "/home/unicorn/pids/unicorn.pid"

    # Path to logs
    stderr_path "/home/unicorn/log/unicorn.log"
    stdout_path "/home/unicorn/log/unicorn.log"

    # Unicorn socket
    listen "/home/rails/tmp/unicorn.botb-v1.sock"

    # Number of processes
    worker_processes 2

    # Time-out
    timeout 30`
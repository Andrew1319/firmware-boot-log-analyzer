# firmware-boot-log-analyzer
Python tool that scans firmware boot/POST logs for known failure signatures (memory training, ECC, ACPI, watchdog, voltage rail faults) and auto-generates a pass/fail test report. CLI exit codes designed for CI/automation pipelines.

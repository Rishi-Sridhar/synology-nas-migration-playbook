# Plan and verify a NAS migration

~~~mermaid
flowchart LR
    Inventory["Inventory source paths, mounts, ACLs and databases"] --> Backup["Verify a recoverable backup"]
    Backup --> Stage["Stage a read-only copy"]
    Stage --> Compare["Compare files and validate remapped paths"]
    Compare --> Switch["Switch one consumer at a time"]
    Switch --> Acceptance["Verify playback, imports, seeding and recovery"]
    Acceptance --> Retire["Retire staging after recorded acceptance"]
    Switch --> Rollback["Restore earlier configuration if validation fails"]
~~~

## Start in a lab

Use Python 3 and two directories of synthetic files. Run the copy verifier on the two folders and confirm it reports a difference after changing a test file. Use the path-mapping auditor with your own generic prefix map to check candidate remaps. Each script's `--help` describes its inputs.

~~~sh
python scripts/verify_copy.py --help
python scripts/audit_path_mappings.py --help
~~~

For deployment examples, see [Compose](../examples/docker-compose.example.yml) and [path mappings](../examples/path-mapping.example.md). Confirm available disk space, an independent backup target, and a maintenance window before changing a real NAS.

## Troubleshoot by boundary

- File counts differ. Compare exclusions and check whether writers were still active during the copy.
- A service sees a different path. Check host and container mount prefixes before updating library metadata.
- Seeding or hard links break. Verify download and library paths resolve to the intended filesystem and inspect link counts locally.
- A staged dataset appears idle. Confirm consumers have accepted the new paths and check the [retirement criteria](staging-retirement.md) before cleanup.

# Execution Records

This directory is the central repository location for reviewed,
sanitized script execution records from all project areas.

## Organization

Records should be grouped by project and run ID:

- `configinfrastructure/`
- `husky-gsc/`
- `omamobile/`
- `other/`

Each published run should include, where available:

- Run ID and UTC start/end times.
- Script name and script SHA-256.
- Exit status and output byte count.
- Output SHA-256.
- Sanitized output log.
- Review notes and provenance.

## Local capture location

The private Termux archive is `~/script-run-archive`.
The runner is `~/run-captured.sh`.
These local paths are not part of this Git repository.

## Publication rules

Raw logs are not uploaded automatically. Every output must be
reviewed for credentials, private keys, device identifiers,
security-sensitive material, and private filesystem paths.
A clean automated scan does not replace manual review.

All project execution records are centralized here rather than
being independently published in the source repositories.

No publication or Git operation is authorized by this README.

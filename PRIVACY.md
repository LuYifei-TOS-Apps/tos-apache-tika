# Apache Tika on TOS privacy policy

The NAS administrator operates this self-hosted service. Authorized callers send documents, request headers and filenames to the NAS for content detection and extraction. Documents and extracted content can contain personal data. Tika returns results to the caller over HTTP and uses temporary container storage where required to process a document. Its default configuration has no document library or user accounts.

The supplied configuration uses local parsers without cloud parsing credentials. Installation and updates contact TOS distribution services, GitHub and the container registry for package and image downloads. External parsers or integrations added by the administrator can send documents or metadata to the services they configure. The administrator should review those integrations before enabling them and use an authenticated TLS proxy for sensitive traffic.

Processing files are temporary. The administrator controls the container and log retention, including backups of logs. Callers control retained copies of source documents and extraction results. Ask the administrator and the calling application operator for access, correction or deletion. To clear residual temporary data, the administrator can recreate the container and handle any retained logs or backups under their retention policy.

Restrict the service port to authorized clients. Direct questions about a particular installation to its NAS administrator. Report package issues through this repository without including private documents or raw logs.

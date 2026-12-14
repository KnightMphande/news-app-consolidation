# Validation results

Automated validation recorded on **14 December 2026**.

## Automated checks

Environment: Python **3.13.5**, Django **6.1.1**, Django REST Framework **3.18.1**,
Sphinx **9.2.0**. Database checks used isolated in-memory SQLite.

| Check | Result |
| --- | --- |
| Complete behavioural suite | **89 tests passed** |
| Django system check | **Passed**, zero issues |
| Migration consistency | **Passed**, no model changes detected |
| PEP 8 for authored Python | **Passed**; generated migrations excluded |
| Python syntax and authored docstrings | **Passed** |
| Strict Sphinx HTML rebuild | **Passed** |
| Documentation links, anchors and referenced assets | **Passed**, 21 HTML pages |
| Git object integrity | **Passed** |
| Private files, environments and build caches excluded | **Passed** |
| Compose YAML and environment consistency | **Passed**, static inspection |

Command output is in [the automated check log](evidence/local_checks_2026-12-14.txt).
Build paths in that log are normalised relative to the project directory.

## Database and deployment results

- **Local MariaDB:** all **89 tests passed**; migrations were current and
  Django reported zero system-check issues.
- **GitHub Codespaces, 25 November 2026:** the Docker image built successfully;
  MariaDB 11.4 became healthy; migrations and role setup completed; the Django
  6.1.1 web container started on port 8000.
- **Browser journeys:** registration and the reader, journalist and editor
  workflows were checked through the forwarded website.

The deployment excerpt is in
[the Codespaces log](evidence/remote_docker_2026-11-25.txt).

## Platform coverage

The automated SQLite run does not exercise the MariaDB server or `mysqlclient`
driver. MariaDB and Docker coverage comes from the separate database and
Codespaces runs listed above. No additional Docker, MariaDB or Python 3.14
execution is claimed for the SQLite run.

The runtime implementation, Dockerfile, Compose configuration and dependency
pins are unchanged. Subsequent updates concern documentation, equivalent source
formatting and Git metadata. Publish `main`, `docs` and `container` together so
that the hosted project includes the complete workflow.

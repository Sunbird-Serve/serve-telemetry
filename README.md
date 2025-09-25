# serve-telemetry
serve-telemetry is a lightweight Spring Boot service that ingests telemetry events from SERVE UI and stores them in Postgres (JSONB). It provides a simple /api/telemetry endpoint with basic validation, deduplication, and security. Designed as an MVP that can later be swapped with Sunbird Obsrv.

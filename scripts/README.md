# scripts

## `smoke_test.py`

A quick end-to-end check of a running copy of the API. It uses only standard Python, with nothing to install.

It checks that health is `UP`, creates a temporary task (status `TODO`), fetches and lists it, updates it to `DONE`, confirms blank titles and invalid statuses return 400, deletes it, and confirms a deleted task returns 404. It cleans up after itself.

Run it by hand:

```bash
python3 scripts/smoke_test.py http://127.0.0.1:8081
```

The `Jenkinsfile` runs it automatically against the new container after each deployment. A passing run shows the deployed API works at that moment. It does not measure uptime or load.

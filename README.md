## Pull-Request CI Check: Vote Image Smoke Test

### What This Check Verifies
The workflow in `.github/workflows/vote-smoke-test.yml` runs on pull requests (`opened`, `synchronize`, `reopened`) against the PR's checked-out commit on `ubuntu-24.04`. It:
1. Builds `./vote/Dockerfile` using `./vote` as the build context (producing the default `final` Gunicorn production stage).
2. Starts a detached container publishing container port `80` to host port `8080`.
3. Polls `GET http://127.0.0.1:8080/` for up to `30` seconds and requires an `HTTP 200` response.
4. Captures `docker inspect` state and full `docker logs` if the container crashes, times out, or returns a non-`200` code, and removes the container and test image afterward.

### How to Rerun
* **In GitHub Actions:** Push a new commit to the PR branch, reopen the PR, or click **Re-run all jobs** on the PR's **Checks** tab.
* **Locally:**
  ```bash
  docker build -f ./vote/Dockerfile -t vote-smoke-local ./vote
  docker run -d --name vote-smoke-local -p 8080:80 vote-smoke-local
  curl -i [http://127.0.0.1:8080/](http://127.0.0.1:8080/)
  docker rm -f vote-smoke-local && docker rmi vote-smoke-local
  ```
### Known Limitation
This smoke test runs the `vote` container in isolation without Redis or PostgreSQL. While `GET /` succeeds (`HTTP 200`) because the Flask route renders `index.html` without querying Redis, submitting a vote (`POST /`) fails in this standalone check because no `redis` service is linked.

### Tested Baseline & Tool Versions
* **Upstream Baseline Commit:** `63e9150ca17af4ed05880d4245e486481f73fcb4`
* **Runner OS:** `ubuntu-24.04` (GitHub-hosted)
* **Tested Commit:** `a60a069`
* **Docker:** `Docker version 28.0.4, build b8034c0`
* **curl:** `curl 8.5.0 (x86_64-pc-linux-gnu) libcurl/8.5.0 OpenSSL/3.0.13 zlib/1.3 brotli/1.1.0 zstd/1.5.5 libidn2/2.3.7 libpsl/0.21.2 (+libidn2/2.3.7) libssh/0.10.6/openssl/zlib nghttp2/1.59.0 librtmp/2.3 OpenLDAP/2.6.10`

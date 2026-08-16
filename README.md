# Assignment No. 4 – API Testing (JSONPlaceholder)

Functional API testing with **Postman** and basic performance testing with **Apache JMeter**, using the public [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API.

## Contents

| File | Purpose |
|---|---|
| `JSONPlaceholder-API-Testing.postman_collection.json` | Postman collection: GET, POST, PUT, DELETE requests with automated test scripts |
| `JSONPlaceholder.postman_environment.json` | Postman environment defining `base_url` |
| `JSONPlaceholder-Load-Test.jmx` | JMeter test plan for basic load testing |
| `README.md` | This file |

Add your exported result screenshots/reports (e.g. `results/summary-report.jtl`, `results/view-results-tree.jtl`, screenshots) alongside these files before submitting.

## Part 1 — Postman (Functional Testing)

### Setup
1. Install [Postman](https://www.postman.com/downloads/).
2. Open Postman → **Import** → select both:
   - `JSONPlaceholder-API-Testing.postman_collection.json`
   - `JSONPlaceholder.postman_environment.json`
3. In the top-right environment selector, choose **JSONPlaceholder Environment** (this sets `base_url = https://jsonplaceholder.typicode.com`).

### Collection structure
- **GET Requests**
  - `GET All Posts` → `GET {{base_url}}/posts`
  - `GET Single Post (id=1)` → `GET {{base_url}}/posts/1`
- **POST Requests**
  - `POST Create New Post` → `POST {{base_url}}/posts`
- **PUT Requests**
  - `PUT Update Post (id=1)` → `PUT {{base_url}}/posts/1`
- **DELETE Requests**
  - `DELETE Post (id=1)` → `DELETE {{base_url}}/posts/1`

Every request has scripts on the **Tests** tab that validate:
- **Status code** (200 for GET/PUT/DELETE, 201 for POST)
- **Response time** (asserted to be under a defined threshold in ms)
- **Response structure** (correct type — object/array — and expected keys)
- **Field values** (e.g. `id`, `title`, `body`, `userId` match what was sent/expected)

### Running the tests
- **Single request:** open any request → **Send** → check the **Test Results** tab.
- **Whole collection:** click the collection → **Run** (opens Postman Collection Runner) → select the environment → **Run JSONPlaceholder API Testing**. Postman will execute all requests in order and show a pass/fail summary for every test assertion.
- **Command line (optional):** if you have Node.js and Newman installed:
  ```bash
  npm install -g newman
  newman run JSONPlaceholder-API-Testing.postman_collection.json -e JSONPlaceholder.postman_environment.json
  ```

> Note: JSONPlaceholder is a fake/mock API — POST, PUT, and DELETE calls are simulated by the server (it returns a realistic response but does not persist changes), which is expected and fine for this assignment.

## Part 2 — Apache JMeter (Basic Load Testing)

### Setup
1. Install [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi) (requires Java).
2. Open JMeter (`jmeter.bat` on Windows or `jmeter.sh` on Mac/Linux).
3. **File → Open** → select `JSONPlaceholder-Load-Test.jmx`.

### Test plan structure
- **Thread Group – "Thread Group - Posts API Users"**
  - Threads (Users): **10**
  - Ramp-Up Period: **5 seconds**
  - Loop Count: **5**  → 50 total requests
- **HTTP Request Sampler**
  - Method: `GET`
  - Protocol: `https`
  - Server: `jsonplaceholder.typicode.com` (via `${HOST}` variable)
  - Path: `/posts/1`
- **Assertions:** response code = 200, response time < 2000 ms
- **Listeners:**
  - **View Results Tree** — inspect individual request/response details and pass/fail per sample
  - **Summary Report** — aggregated statistics across all samples

### Running the test
1. Click the green **Start** (▶) button in the JMeter toolbar.
2. Watch results populate live in **View Results Tree** and **Summary Report**.
3. When the run finishes, review in the **Summary Report** tab:
   - **Average / Min / Max response time**
   - **Throughput** (requests per second)
   - **Error %** (should be 0% under normal conditions)
4. Save results for submission:
   - Right-click each listener → **Save Table Data** (or configure a filename on the listener and re-run) to export `.jtl`/`.csv` result files.
   - Take screenshots of both listener views.

### Optional: run headless (no GUI) and generate an HTML report
```bash
jmeter -n -t JSONPlaceholder-Load-Test.jmx -l results/results.jtl -e -o results/html-report
```
This produces `results/results.jtl` (raw results) and an HTML dashboard report in `results/html-report/` — useful for the submission screenshots/reports.

## Summary of What Was Tested

| Layer | Tool | Focus |
|---|---|---|
| Functional | Postman | Correct status codes, response schema, and field-level correctness for GET/POST/PUT/DELETE on `/posts` |
| Performance | JMeter | Response time, throughput, and error rate under 10 concurrent users × 5 loops (50 requests) against `GET /posts/1` |


# From plain Python to local HTTP

Fork or clone a complete project, validate it without importing the business module, then start the local preview.

**Prerequisite:** Python 3.10 or newer. The example pins `apizit-linking[preview,models]==1.0.1` for repeatable behavior.

## 1. Get the project {#get-the-project}

[Fork the public repository](https://github.com/chipsi44/apizit-linking-examples/fork) to experiment in your own GitHub account, or clone it directly:

Terminal

```text
git clone https://github.com/chipsi44/apizit-linking-examples.git
cd apizit-linking-examples
python -m venv .venv
```

### Activate the virtual environment {#activate}

Windows PowerShell

```text
.venv\Scripts\Activate.ps1
```

macOS or Linux

```text
source .venv/bin/activate
```

## 2. Install the local preview {#install}

The repository dependency installs the standalone binding engine, FastAPI adapter, multipart support, and Uvicorn development server:

Terminal

```text
python -m pip install -r requirements.txt
```

For validation without preview, the smaller core installation is sufficient:

Core only

```text
python -m pip install "apizit-linking==1.0.1"
```

## 3. Inspect the complete project {#inspect}

The runnable root project has one business file and one HTTP contract.

hello.py

```python
def hello() -> dict[str, str]:
    return {"message": "Hello from APIZIT Linking!"}
```

apizit_linking.yaml

```yaml
version: 1

runtime:
  language: python
  version: "3.12"

routes:
  - path: /hello
    method: GET
    function: hello:hello
```

The Python module has no APIZIT Linking or web-framework import. The `function` value names the module and top-level function as `module:function`.

## 4. Validate without executing business code {#validate}

Terminal

```text
apizit-linking validate .
```

A successful result reports that the definition is valid and compiled one route.

Expected output

```text
APIZIT linking definition is valid: .../apizit_linking.yaml
Compiled routes: 1
```

Validation parses the Python source with the AST. It checks the route, function, signature, parameter bindings, and collisions without importing or calling `hello.py`.

## 5. Preview and call the route {#preview}

Terminal 1

```text
apizit-linking preview . --port 8080
```

Keep that process running. From another terminal:

Terminal 2

```text
curl http://127.0.0.1:8080/hello
```

Response · 200 OK

```json
{"message":"Hello from APIZIT Linking!"}
```

Stop the preview with Ctrl+C.

**Local development only.** Preview binds to `127.0.0.1` by default. It is not a production server, authentication layer, or sandbox. Starting it imports and executes trusted customer code in the server process.

## Run the same Hello World on APIZIT TEST {#apizit-test}

For this optional exercise, use an APIZIT TEST account with permission and capacity to scan and launch an API. The standalone command `apizit-linking` validates and previews your project. The hosting command `apizit` comes from a second package, `apizit-cli`, and requires Python 3.12 or later.

**Prepare the source.** Make a new, empty folder outside the examples checkout. Copy just `hello.py` and `apizit_linking.yaml` from the repository root. Add a `requirements.txt` containing the line `# No third-party application dependencies`. The hosted Hello World uses the standard library and APIZIT supplies the Linking runtime. Keep the gallery, preview tools and virtual environment in the original checkout.

**Choose a name and a health route.** In the new folder, save the following as `apizit_config.yaml`. Choose a project name available in your TEST workspace. The health path is `/hello`, the route this project actually implements.

```yaml
version: 2
project:
  name: my-linking-hello
health_check:
  mode: custom
  path: /hello
```

**Scan the project.** Install the published CLI with `python -m pip install apizit-cli==0.4.0b1`. Open a terminal in the new folder. Sign in to TEST and select the intended workspace. If TEST asks for a profile after login, run `apizit account setup --endpoint https://api-test.apizit.com/v1` before selecting your workspace.

```text
apizit login --endpoint https://api-test.apizit.com/v1
apizit workspace use --endpoint https://api-test.apizit.com/v1
apizit workspace show --endpoint https://api-test.apizit.com/v1
apizit scan . --wait --verbose --endpoint https://api-test.apizit.com/v1
```

**Launch from the scan.** Review the scan for `GET /hello`. Replace `SCAN_ID` with the successful scan ID. Wait for the active release, then copy its URL.

```text
apizit deploy --from-scan SCAN_ID --wait --endpoint https://api-test.apizit.com/v1
```

**Call the live example.** Append `/hello` to the release URL, keeping any existing stage or path prefix. A successful GET returns HTTP 200 and `{"message":"Hello from APIZIT Linking!"}`, the same result as the local preview. If waiting times out, use `apizit job wait JOB_ID --endpoint https://api-test.apizit.com/v1` with the returned job ID. When finished with a disposable API, select its exact ID in that TEST workspace before deleting it.

## Where to go next {#next}

- [Exercise path, query, body, package, and CRUD examples]({{docs}}/examples/)
- [Learn the complete V1 linking contract]({{docs}}/reference/linking-yaml/)
- [See every validate and preview option]({{docs}}/reference/cli/)

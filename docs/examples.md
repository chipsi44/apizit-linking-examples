# Forkable example APIs

Every project has its own manifest and framework-independent Python code. Copy one, run it as-is, or pin it as an APIZIT integration fixture.

The gallery is tested with **APIZIT Linking 1.0.1**. The original examples retain legacy binding; the persistent example adds typed models and explicit HTTP/security policy. Their business modules import neither APIZIT Linking, FastAPI, nor Flask.

## Project catalogue {#catalogue}

Repository root · 1 route

### Hello World

The smallest complete function-to-route project.

- GET
- module:function
- preview

[View project on GitHub](https://github.com/chipsi44/apizit-linking-examples)

examples/path-and-query-parameters · 1 route

### Path and query parameters

Explicit request sources, `int`/`bool` conversion, and a Python default.

- path
- query
- defaults

[View project on GitHub](https://github.com/chipsi44/apizit-linking-examples/tree/main/examples/path-and-query-parameters)

examples/json-body · 1 route

### JSON body

Required and optional top-level body fields with typed conversion, nullable values, and defaults.

- POST
- body
- list[str]

[View project on GitHub](https://github.com/chipsi44/apizit-linking-examples/tree/main/examples/json-body)

examples/error-handling · 1 route

### Error handling

Structured request-resolution failures and the generic boundary for an unhandled business exception.

- 400
- 500
- conversion

[View project on GitHub](https://github.com/chipsi44/apizit-linking-examples/tree/main/examples/error-handling)

examples/multi-module-api · 1 route

### Multi-module API

A dotted target inside a Python package, with a package-relative import performed by the linked function.

- package
- dotted target
- relative import

[View project on GitHub](https://github.com/chipsi44/apizit-linking-examples/tree/main/examples/multi-module-api)

examples/task-api · 5 routes

### Task API

A realistic CRUD-style service using path, query, and body inputs with process-local state.

- GET
- POST
- PATCH
- DELETE

[View project on GitHub](https://github.com/chipsi44/apizit-linking-examples/tree/main/examples/task-api)

### Persistent task API

The separate `examples/persistent-api` project adds SQLite, nested models and reader/writer permissions. Its five method and path combinations match the process-local Task API. Follow the [persistent API guide]({{docs}}/guides/persistent-api/) to configure a disposable local database and credentials, create a task and read it back.

## Route matrix {#routes}

| Project | Method | Path | Linked function |
| --- | --- | --- |
| Hello World | GET | `/hello` | `hello:hello` |
| Path and query | GET | `/users/{user_id}/greeting` | `greetings:get_greeting` |
| JSON body | POST | `/products` | `products:create_product` |
| Error handling | GET | `/divide` | `calculator:divide` |
| Multi-module API | GET | `/products/{product_id}/quote` | `catalog.service:quote` |
| Task API | GET | `/tasks` | `tasks:list_tasks` |
| Task API | POST | `/tasks` | `tasks:create_task` |
| Task API | GET | `/tasks/{task_id}` | `tasks:get_task` |
| Task API | PATCH | `/tasks/{task_id}` | `tasks:update_task` |
| Task API | DELETE | `/tasks/{task_id}` | `tasks:delete_task` |

## Validate or run any project {#run}

```text
python -m pip install -r requirements.txt

apizit-linking validate examples/task-api
apizit-linking preview examples/task-api --port 8080
```

Start these commands from the repository root. Use `.` for Hello World or the exact `examples/...` directory for a gallery project. Keep the preview running while you try that project's requests in a second terminal. The persistent example also needs the environment variables from its guide.

For a first hosted exercise, follow [Hello World on APIZIT TEST]({{docs}}/quickstart/#apizit-test). Each gallery folder is its own project. A task stored in process memory or in a local SQLite file has different persistence requirements from a stateless greeting or price calculation.

### Give a hosted example a health route {#hosted-health}

Some examples expose only a POST or a GET that needs inputs. They work in local preview. On TEST a scan can succeed and the release can still fail its automatic health check at `/` with HTTP 404. Give TEST a quick GET it can call without arguments. Keep the original route so you can test its real behavior after launch.

In your copy of the gallery project, add `health.py` beside `apizit_linking.yaml`.

```python
def health() -> dict[str, str]:
    """Report that the example is ready to receive requests."""
    return {"status": "ok"}
```

Append the following entry to the existing `routes:` list in `apizit_linking.yaml`, keeping its indentation.

```yaml
  - path: /health
    method: GET
    function: health:health
```

In the version 2 `apizit_config.yaml` from the quickstart, set the top-level `health_check` to the following value.

```yaml
health_check:
  mode: custom
  path: /health
```

Validate the project, scan the revised source and deploy from the new scan ID. Check that `GET /health` returns HTTP 200 and `{"status":"ok"}`. Then try the original example request, such as `GET /users/42/greeting?verbose=true` or `POST /products` with the JSON body from that project's README. The standalone Hello World can use its existing `GET /hello` as its health route.

### Use the whole repository as a test fixture

The integration suite compiles every manifest, rejects framework imports in business files, invokes all routes through the actual ASGI adapter, and runs the complete task lifecycle.

 [Fork on GitHub](https://github.com/chipsi44/apizit-linking-examples)

## The three V1 demonstrations

1. The multi-module library retains its original Python files and direct behavior while YAML exposes its functions.
2. [Persistent API]({{docs}}/guides/persistent-api/): SQLite, nested models, owner permissions and correct HTTP without APIZIT.
3. [Route diagnosis]({{docs}}/guides/trace-route-to-python/): an observed event locates source; export/diff and tests control a correction.

The process-local task gallery remains a legacy demonstration, not durable storage. Fork the repository, run its tests and use the example matching your intended boundary.

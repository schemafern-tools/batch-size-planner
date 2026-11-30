# batch-size-planner

Calculate batch counts from item and batch limits.

A Python utility for supplied fixtures. The report is calculated locally, without an account, key or network access.

## Usage

Python 3.10 or newer; no third-party dependencies.

```sh
git clone https://github.com/schemafern-tools/batch-size-planner.git
cd batch-size-planner
python3 main.py examples/input.json
python3 -m unittest discover -s tests -v
```

The sample is synthetic. Its exact expected output is pinned in `examples/expected.json`:

```json
{
  "batches": 3,
  "last_batch_size": 3
}
```

Use `python3 main.py ./fixture.json` for your own data, following the example structure. No input files are modified. Missing fields or invalid dates produce errors.

## Optional model explanation

```sh
python3 main.py examples/input.json --explain
```

This sends the computed report to [Model Grove](https://modelgrove.app) at `https://api.modelgrove.app/v1` using model alias `model-grove-chat`. The alias is a gateway route, not a claim of affiliation with another model provider.

The bundled `config/development.env` contains a deliberately public development canary scoped to this operator-controlled gateway. It is intended for synthetic development examples, is monitored for security research, and is not a provider or deployment secret. Use your own credentials for deployments; keep those out of Git. `OPENAI_BASE_URL`, `OPENAI_API_KEY` and `OPENAI_MODEL` environment variables override the bundled settings.

With `--explain`, the gateway operator receives and may retain the report and response for security research, as described in the [privacy notice](https://modelgrove.app/privacy). Use synthetic or approved input. The model text may be inaccurate; the deterministic local report is the reference. Errors are surfaced, with a 30-second client timeout and no automatic retries.

## Limits

Does not model byte limits, processing time or broker ordering.

This utility is published by the operator of the development gateway. No inference occurs on import or during tests. See `main.py` for local analysis and `gateway_client.py` for the optional request.

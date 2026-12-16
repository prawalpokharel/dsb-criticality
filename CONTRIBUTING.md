# Contributing

Thanks for taking a look. Bug reports, results from your own system and pull requests are all welcome. I review pull requests within a few days.

## Where to start

Issues labelled [`good first issue`](https://github.com/prawalpokharel/dsb-criticality/labels/good%20first%20issue) are small and self-contained. Some other things that would help:

- Add a deployment map for DeathStarBench's `mediaMicroservices` variants or for TrainTicket
- Read OpenTelemetry (OTLP JSON) traces as well as Jaeger's format
- Model cache fallback, so a memcached miss that falls back to MongoDB is not counted as a failed request

If you ran this on your own data or cluster, open an issue with what you saw, even if the result was bad. Negative results are reported in the README like any other.

## Setup

```bash
pip install -e '.[test]'
```

## Before you open a pull request

- Run the tests: `pytest`
- Keep a pull request to one change, and say in its description what you measured if it changes a result.
- If a change moves a number in the README, update the README in the same pull request.

## Questions

Open an issue, or email prawal.pokharel7@gmail.com.

# Getting started

## Install

=== "uv"

    ```bash
    uv add interlock-cb
    ```

=== "pip"

    ```bash
    pip install interlock-cb
    ```

=== "poetry"

    ```bash
    poetry add interlock-cb
    ```

The core is pure standard library. External integrations are optional extras —
add the ones you need (same names with `pip install` / `poetry add`):

```bash
uv add 'interlock-cb[fastapi]'  # CircuitOpenError -> 503 + Retry-After
uv add 'interlock-cb[litestar]' # same for Litestar
uv add 'interlock-cb[httpx2]'   # per-host httpx2 transport
uv add 'interlock-cb[httpx]'    # per-host httpx transport
uv add 'interlock-cb[aiohttp]'  # per-host aiohttp client middleware
uv add 'interlock-cb[requests]' # per-host requests session adapter
uv add 'interlock-cb[tenacity]' # retry x breaker composition helpers
uv add 'interlock-cb[redis]'    # shared distributed state
uv add 'interlock-cb[otel]'     # OpenTelemetry metrics listener
```

## Create a breaker

A breaker is named and configured once, then reused:

```python
from interlock import CircuitBreaker, Config

breaker = CircuitBreaker(
    name='payments',
    config=Config(failure_rate_threshold=0.5, minimum_number_of_calls=20),
)
```

The defaults follow resilience4j: trip at a 50% failure rate, stay open for
60s, then admit up to 10 probe calls and decide from their outcomes. Two
defaults are interlock's own. The rate counts after 10 calls, where
resilience4j waits for 100, and the probes go one at a time, where resilience4j
admits them concurrently. See [Configuration](guides/configuration.md) for
every option.

For an existing production dependency, start with
`initial_state=State.METRICS_ONLY`: calls are always admitted while their
outcomes populate the window. Tune thresholds from real traffic, then deploy a
new breaker in the default `CLOSED` state. See
[Safe production rollout](guides/states.md#safe-rollout).

## Three ways to protect work

All three run over the same `call()` primitive.

### Decorator

```python
@breaker
def charge(amount: int) -> str:
    return gateway.charge(amount)
```

The decorator preserves the wrapped signature and its sync/async nature — type
checkers still see `charge` as `(int) -> str`.

### `breaker.call`

```python
result = breaker.call(gateway.charge, 100)
```

`call` inspects the callable to pick the sync or the async path. Where that is
already known — a synchronous client, an awaited handler — `call_sync` and
`call_async` skip the inspection:

```python
result = breaker.call_sync(gateway.charge, 100)
result = await breaker.call_async(client.get, url)
```

`call_sync` never awaits, so passing a coroutine function to it records the
coroutine's creation rather than its outcome. Reach for these on a hot path that
calls the same shape every time; `call` is the right default everywhere else.

### Context manager

```python
with breaker:
    gateway.charge(100)
```

!!! note "Contract difference"
    The decorator and `call` see a callable, so result-based classification and
    slow-call detection both apply. The context manager sees only the block —
    its exception and duration — so classification by **return value** is not
    available there. Need result-based classification? Use the decorator or
    `call`.

## Async

The same instance handles async. The decorator and `call` detect a coroutine
function; the instance is also an async context manager:

```python
@breaker
async def fetch(url: str) -> bytes:
    return await client.get(url)


result = await breaker.call(client.get, url)

async with breaker:
    await client.get(url)
```

## Handle rejections

When the circuit is not closed, the call is rejected with `CircuitOpenError`:

```python
from interlock import CircuitOpenError

try:
    breaker.call(gateway.charge, 100)
except CircuitOpenError as exc:
    # exc.breaker_name, exc.retry_after (seconds, may be None), exc.last_failure
    raise
```

## Inspect state

```python
breaker.state  # State.CLOSED / OPEN / HALF_OPEN / ...
breaker.snapshot()  # WindowSnapshot: total_calls, failed_calls, slow_calls,
# .failure_rate, .slow_call_rate
```

## Test without sleeping

Time enters the breaker only through the injected `Clock`, an object with a
`monotonic()` method. A fake one lets a test drive every transition directly:

```python
import pytest

from interlock import CircuitBreaker, CircuitOpenError, Config, State


class FakeClock:
    def __init__(self) -> None:
        self.now = 0.0

    def monotonic(self) -> float:
        return self.now


def test__failures_open_then_probe_closes() -> None:
    clock = FakeClock()
    breaker = CircuitBreaker(
        name='orders-api',
        config=Config(
            minimum_number_of_calls=5,
            window_size=5,
            wait_duration_in_open=30.0,
            permitted_calls_in_half_open=1,
        ),
        clock=clock,
    )

    def fail() -> None:
        raise ConnectionError

    for _ in range(5):
        with pytest.raises(ConnectionError):
            breaker.call(fail)
    assert breaker.state is State.OPEN

    with pytest.raises(CircuitOpenError):
        breaker.call(fail)

    clock.now += 30.0
    assert breaker.call(lambda: 'ok') == 'ok'
    assert breaker.state is State.CLOSED
```

After `wait_duration_in_open` the next call is admitted as a probe. With
`permitted_calls_in_half_open=1` that probe is the whole round, so its success
closes the circuit. The same test through a FastAPI route is on the
[FastAPI page](integrations/fastapi.md#testing-the-lifecycle).

## Next steps

- [Runnable demo](demo.md) — watch a breaker trip and recover, then debug it
- [Configuration](guides/configuration.md)
- [States & manual control](guides/states.md)
- [Failure classification](guides/failure-classification.md)
- [Observability](guides/observability.md)
- [Integrations](integrations/index.md) — FastAPI, Litestar, httpx2, httpx, aiohttp, requests, tenacity, Redis
- [Resilience pipeline](guides/pipeline.md) — compose timeout, bulkhead, retry and fallback around the breaker

# Streaming percentiles

Compute p50/p95/p99 from a stream of numbers — dependency-free.

Python Histogram uses only the python standard library; there is no service or dependency to install.

```
percentile.py
```
Run the Python Histogram test next to the implementation for concrete examples.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `percentile.py` wraps the call in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a histogram example that is the entire dependency story.

**How much of this is reusable?**  
`percentile.py` is the only part worth copying; everything else exists to make the example runnable on its own.

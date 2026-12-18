# Streamlit Development

* https://docs.streamlit.io/develop/concepts

## Architecture and execution

### Caching


Streamlit runs your script from top to bottom at every user interaction or code change. This execution model makes development super easy. But it comes with two major challenges:

1. Long-running functions run again and again, which slows down your app.
2. Objects get recreated again and again, which makes it hard to persist them across reruns or sessions.

Streamlit lets you tackle both issues with its built-in caching mechanism. Caching stores the results of slow function calls, so they only need to run once. This makes your app much faster and helps with persisting objects across reruns.

```python
@st.cache_data
def long_running_function(param1, param2):
    return …
```

## Connections & secrets

* https://docs.streamlit.io/develop/concepts/connections/connecting-to-data

### 
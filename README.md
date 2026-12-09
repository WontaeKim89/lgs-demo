# lgs-demo

An example LangGraph agent (`demo_agent/`) whose [langgraph-swagger](https://github.com/WontaeKim89/langgraph-swagger) map is rebuilt and published on every push to `main`.

**Live map:** https://wontaekim89.github.io/lgs-demo/

Set up with one command from the repo root:

```bash
uv tool install git+https://github.com/WontaeKim89/langgraph-swagger
lgs publish
```

`lgs publish` wrote `.github/workflows/langgraph-swagger.yml`, opened a PR and turned on GitHub Pages. No LLM key is used; the build only imports the graph.


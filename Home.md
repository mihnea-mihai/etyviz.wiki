Welcome to the etyviz wiki!

```mermaid

graph LR

subgraph pre
    pre.staging[staging] --> pre.entry[entry]
    pre.entry --> pre.link[link]
end

subgraph core
    pre.entry & core.lang[lang] --> core.node[node]
    pre.link & core.node --> core.edge[edge] --> core.graph[graph]
end

subgraph ui
    core.node & core.lang --> ui.node[node]
    %% core.edge & ui.node --> ui.edge[edge]
    ui.node & core.graph --> ui.graph[graph]
end

```
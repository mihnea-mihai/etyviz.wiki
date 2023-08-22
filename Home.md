Welcome to the etyviz wiki!

```mermaid
graph TB

subgraph filldb
    %% direction TB
    staging --parse_entry--> entry --> raw_template --> template
    template --> expanded_template --> raw_link --> real_raw_link
end

subgraph core
    %% direction TB
    entry --"fill_word()"--> word
    word --"word_dot()"--> word
    link_type --> expanded_template & raw_link
    language --> real_raw_link --"fill_link()"--> link
    word ------> link
end
```
```mermaid
flowchart LR
    wiktionary[Wiktionary]

    subgraph kaikki[kaikki.org]
        kaikki.jsonl[jsonl]
    end

    wiktionary -->|wiktextract| kaikki

    subgraph entry
        entry.jdoc[jdoc]
        entry.id[id]
        entry.word[word]
        entry.lang_code[lang_code]
        entry.etym_no[etym_no]
        entry.pos[pos]
        entry.gloss[gloss]
        entry.templates[templates]
    end

    kaikki.jsonl -->|Python,\npsycopg| entry.jdoc

    entry.jdoc -->|"->>'word'"| entry.word
    entry.jdoc -->|"->>'lang_code'"| entry.lang_code
    entry.jdoc -->|"->>'etymology_number'"| entry.etym_no
    entry.jdoc -->|"->>'pos'"| entry.pos
    entry.jdoc -->|"#>>ARRAY['senses', '0',\n'glosses', '0']"| entry.gloss
    entry.jdoc -->|"->'etymology_templates'"| entry.templates

    subgraph word
        word.id[id]
        word.word[word]
        word.lang_code[lang_code]
        word.etym_no[etym_no]
        word.pos[pos]
        word.gloss[gloss]
    end

    entry.id --> word.id
    entry.word --> word.word
    entry.lang_code --> word.lang_code
    entry.etym_no --> word.etym_no
    entry.pos --> word.pos
    entry.gloss --> word.gloss

    subgraph raw_template
        raw_template.w1[w1]
        raw_template.jdoc[jdoc]
    end

    entry.id --> raw_template.w1
    entry.templates -->|"jsonb_array_elements()"| raw_template.jdoc
```
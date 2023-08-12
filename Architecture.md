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
    entry.templates ==>|"jsonb_array_elements()"| raw_template.jdoc

    subgraph template
        template.w1[w1]
        template.name[name]
        template.args[args]
    end

    raw_template.w1 --> template.w1
    raw_template.jdoc -->|"->> 'name'"| template.name
    raw_template.jdoc -->|"-> 'args'"| template.args

    subgraph expanded_template
        expanded_template.w1[w1]
        expanded_template.name[name]
        expanded_template.lang_code[lang_code]
        expanded_template.key[key]
        expanded_template.value[value]
    end

    template.w1 --> expanded_template.w1
    template.name --> expanded_template.name
    template.args -->|"->>'1' or ->>'2'"| expanded_template.lang_code
    template.args -->|"jsonb_each_text().key"| expanded_template.key
    template.args -->|"jsonb_each_text().value"| expanded_template.value

    subgraph raw_link
        raw_link.w1[w1]
        raw_link.type[type]
        raw_link.w2_word[w2_word]
        raw_link.w2_lang_code[w2_lang_code]
    end

    expanded_template.w1 --> raw_link.w1
    expanded_template.name --> raw_link.type
    expanded_template.key -->|WHERE key =| raw_link.w2_word
    expanded_template.value --> raw_link.w2_word
    expanded_template.lang_code --> raw_link.w2_lang_code

    subgraph language
        language.code[code]
        language.name[name]
        language.diacr[diacr]
        language.real_code[real_code]
    end

    raw_link.w2_lang_code --o language.code

    subgraph real_raw_link
        real_raw_link.w1[w1]
        real_raw_link.type[type]
        real_raw_link.w2_word[w2_word]
        real_raw_link.w2_lang_code[w2_lang_code]
    end

    raw_link.w1 --> real_raw_link.w1
    raw_link.type --> real_raw_link.type
    raw_link.w2_word -->|"conv_link_word()"| real_raw_link.w2_word
    language.diacr --> real_raw_link.w2_word
    language.real_code -->|"conv_link_lang_code()"| real_raw_link.w2_lang_code

    subgraph link
        link.w1[w1]
        link.type[type]
        link.w2[w2]
    end

    real_raw_link.w1 --> link.w1
    real_raw_link.type --> link.type
    real_raw_link.w2_word --o word.word
    real_raw_link.w2_lang_code --o word.lang_code
    word.id --> link.w2
```
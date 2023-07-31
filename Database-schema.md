```mermaid
classDiagram
    direction LR
    class staging {
        jsonb jdoc
    }

    class entry {
        text word
        text lang_code
        text etym_no
        text pos
        text gloss
        jsonb templates
        id() int
    }

    class word {
        text word
        text lang_code
        text etym_no
        text pos
        text gloss
        int id
        dot() text
    }

    class template {
        int w1
        text name
        jsonb args
    }

    class raw_link {
        int w1
        text name
        text wh_word
        text w2_lang_code
    }

    class lk["link"] {
        int w1
        text type
        int w2
    }

    staging --|> entry
    entry --|> word
    entry --|> template
    template --|> raw_link
    raw_link --|> lk
```
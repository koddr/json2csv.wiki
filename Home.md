# Welcome to the `json2csv` wiki!

There are general recommendations for **preparing** the input data, 
**examples** of using the [`json2csv`][json2csv_link] package and **output** 
data variants of CSV files. 

## Input data

### Intents

Let's create a new JSON file with name `intents-file.json` and this 
structure for key-values:

```json
{
  "greetings": [
    "hi", "hello", "hey"
  ],
  "questions": [
    "why", "what for", "where", "when"
  ],
  "farewells": [
    "bye", "goodbye", "see you later"
  ]
}
```

In this JSON structure:

- key is a name of the intent (in the output CSV file);
- values are list of the words that must be qualified (assigned to the intent);

### Filter

Let's create a new JSON file with name `filter-file.json` and **only** this 
structure for key-values:

```json
{
  "skip_prefixes": [
    "+", "-"
  ],
  "skip_suffixes": [
    "!", ")"
  ],
  "skip_words": [
    "hate", "death", "shut up"
  ]
}
```

> ⚠️ Please note: keys **should not be changed** because they're used
> internally to filter through the list in the `json2csv` package.

In this JSON structure:

- key is a name of the list to filter input strings:
  - `skip_prefixes` is a list of the prefixes;
  - `skip_suffixes` is a list of the suffixes;
  - `skip_words` is a list of the words;
- values are list of the words (prefixes, suffixes) that must be skipped;

[json2csv_link]: https://github.com/koddr/json2csv

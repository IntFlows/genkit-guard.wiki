The PII guard masks sensitive information before sending prompts to the LLM.

## Overview
This package follow two approaches for PII Identification

* Analyzes the input prompt across common regex patterns [Email, PHONE etc.]
* Semantically matches input prompt using bert-base-NER embeddings

## Supported PII Types
* Emails

* Phone numbers

* Names (NER)

* AU identifiers (TFN, ABN, Medicare)

... More coming soon

## Reversible Masking
Input:

```"My email is john.doe@example.com"```

Masked:

```"My email is [[EMAIL_0]]"```

Unmasked after LLM response:

```"Send a confirmation to john.doe@example.com"```
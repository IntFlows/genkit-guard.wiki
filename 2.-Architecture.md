## Pipeline Flow
* Input received

* Intent guard (optional)

* PII masking (optional)

* LLM call

* PII unmasking (optional)

* Output returned

## Model Loading
Models are downloaded once and cached in /models folder

## Performance Notes
MiniLM loads in ~200ms warm

PII regex + NER runs in <10ms for typical prompts
No network calls for guard logic

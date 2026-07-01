# JSON Schema Portfolio

A curated collection of real-world JSON Schema examples demonstrating advanced schema design, validation logic, deep nesting, API contracts, and best practices in data modeling.

## Examples

| File | Description |
|------|-------------|
| [`01_basic_data_types.json`](./01_basic_data_types.json) | Core types, formats, and field-level documentation |
| [`02_deeply_nested_invoice.json`](./02_deeply_nested_invoice.json) | Complex invoice schema with deep nesting & repetition |
| [`03_validation_logic.json`](./03_validation_logic.json) | Sum constraints, null-testing, conditional validation |
| [`04_api_contract.json`](./04_api_contract.json) | REST API request/response contract schema |
| [`05_pdf_extraction_schema.json`](./05_pdf_extraction_schema.json) | Extracting structured data from unstructured documents |
| [`06_reusable_definitions.json`](./06_reusable_definitions.json) | `$defs` / `$ref` for scalable, reusable components |

## Key Concepts Demonstrated

- **Data Types & Formats** — strings, numbers, booleans, arrays, objects, dates, emails, URIs
- **Required vs Optional Fields** — explicit field-level requirements
- **Deep Nesting** — multi-level objects with arrays of objects
- **Repetition Patterns** — `items`, `minItems`, `maxItems`, `uniqueItems`
- **Validation Logic** — `minimum`, `maximum`, `pattern`, `enum`, `if/then/else`, `allOf`, `anyOf`
- **Sum Requirements** — cross-field arithmetic constraints via `if/then`
- **Null Testing** — `type: ["string", "null"]` and nullable fields
- **Reusable Definitions** — `$defs` and `$ref` for DRY schema design
- **API Contracts** — request body, response body, and error schema definitions
- **Field Documentation** — `title`, `description`, `examples`, `default` on every field


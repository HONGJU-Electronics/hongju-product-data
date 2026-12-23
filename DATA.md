# Data dictionary / 字段说明

- `products.jsonl` has one record per exact model and embeds parameter records.
- `products.csv` indexes the nine exact products and corresponding manufacturer drawings.
- `parameters.csv` has 69 observations. Each row contains a value, source unit and conditions as printed, drawing page, and source evidence.
- `source_pdf_sha256` identifies the archived Chinese-site source PDF. The drawing revision and date are separate from the dataset version.
- `missing_fields` lists unrecorded parameter categories. Missing fields must not be filled with zero or inferred from another model.

`products.jsonl` 每行一个型号。参数表每行一条参数，保留原始单位、限定条件、页码和来源证据。缺失字段留空，图纸版次与数据版本分别记录。历史认证标识依照原图记录，现行有效性需向宏聚核实。

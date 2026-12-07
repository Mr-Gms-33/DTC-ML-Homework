# Homework 9 — Serverless Deep Learning

ONNX hair classifier packaged as an AWS Lambda-compatible handler.

## Answers

| Question | Answer |
|---|---|
| 1. Output node name | `output` |
| 2. Target size | `200x200` |
| 3. First R channel value | `-1.056` |
| 4. Local ONNX probability | `0.728` |
| 5. Lambda base image | `public.ecr.aws/lambda/python:3.13` |
| 6. Container `straight_probability` | `0.728` |

## Reproduce

```bash
cd 09-serverless
python -m pip install -r requirements.txt

PREFIX="https://github.com/alexeygrigorev/large-datasets/releases/download/hairstyle"
curl -fL -o hair_classifier_v1.onnx.data "${PREFIX}/hair_classifier_v1.onnx.data"
curl -fL -o hair_classifier_v1.onnx "${PREFIX}/hair_classifier_v1.onnx"
curl -fL -o sample.jpeg \
  "https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"

python smoke_test.py
```

Optional local Lambda container (requires Docker Desktop running):

```bash
docker build -t mlzoomcamp-2026-serverless .
docker run --rm -p 9000:8080 mlzoomcamp-2026-serverless
```

Then invoke:

```bash
curl -s \
  -XPOST 'http://localhost:9000/2015-03-31/functions/function/invocations' \
  -H 'Content-Type: application/json' \
  -d '{"image_url":"https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg"}'
```

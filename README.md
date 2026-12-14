# RCS System Checker API | NumberChecker

The RCS System export adds a third column for the operating system. The [standard RCS export](https://github.com/numberchecker-ai/rcs-checker-api) contains just the phone number and activation status.

[Product overview](https://numberchecker.ai/products/rcs-system-checker) · [API reference](https://docs.numberchecker.ai/rcs-system-checker) · [Pricing](https://numberchecker.ai/pricing)

## What does an empty system field mean?

The system value can be empty when RCS is unavailable or when the operating system could not be determined. Read the activation column independently. Preserve the trailing comma in rows with an empty final field.

The example uses the capitalization shown in the API reference.

## [Sample export](sample-result.csv)

```csv
number,activated,system
+12025550101,yes,Android
+12025550102,no,
```

These rows are fictional. Use authorized data only and keep result files private. Download the file within 60 days of task creation. An expired task returns HTTP 410 without a download link.

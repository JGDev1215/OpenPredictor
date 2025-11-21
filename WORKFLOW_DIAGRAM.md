# Data Extraction Workflow - Visual Guide

## Simple Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      YOUR CSV FILE                          │
│                                                             │
│  time,open,high,low,close                                  │
│  2025-11-18T19:31:00Z,21500.5,21505.0,21498.0,21502.3    │
│  2025-11-18T19:32:00Z,21502.0,21508.0,21501.0,21506.5    │
│  ...                                                        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│               extract_and_analyze.py                         │
│                                                             │
│  Step 1: Identify Instrument                               │
│  ├─ Filename: "NQ_1min_data.csv"                          │
│  ├─ Detected: NQ → US100                                   │
│  └─ Timezone: America/New_York                             │
│                                                             │
│  Step 2: Load & Parse CSV                                  │
│  ├─ Read CSV file                                          │
│  ├─ Parse timestamps (UTC)                                 │
│  ├─ Set datetime as index                                  │
│  └─ Validate columns                                       │
│                                                             │
│  Step 3: Convert Timezone                                  │
│  ├─ UTC → America/New_York                                 │
│  └─ Make timezone-aware DataFrame                          │
│                                                             │
│  Step 4: Prepare Data                                      │
│  ├─ Get latest timestamp                                   │
│  ├─ Verify data format                                     │
│  └─ Ready for prediction model                             │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│            prediction_model_v3.py                           │
│                  (YOUR MODEL)                               │
│                                                             │
│  • Calculate reference levels                              │
│  • Apply weights                                           │
│  • Calculate depreciation                                  │
│  • Determine bias (BULLISH/BEARISH/NEUTRAL)               │
│  • Calculate confidence score                              │
│  • Generate complete analysis                              │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│                                                             │
│  Console:  ═════════════════════════════════════════════  │
│            ANALYSIS REPORT – v3.0                          │
│            Instrument: US100                               │
│            Bias: BULLISH                                   │
│            Confidence: 45.67%                              │
│            ...                                             │
│                                                             │
│  File:     prediction_result_US100_20251119_143000.json   │
└─────────────────────────────────────────────────────────────┘
```

## Component Interaction

```
┌──────────────────────┐
│   Your CSV File      │
│   NQ_data.csv        │
└──────────┬───────────┘
           │
           │ read
           ▼
┌──────────────────────┐
│  DataExtractor       │──────┐
│  (in extract script) │      │ uses
└──────────┬───────────┘      │
           │                   ▼
           │            ┌──────────────────────┐
           │            │ instrument_identifier│
           │            │ (existing module)    │
           │            └──────────────────────┘
           │
           │ passes DataFrame
           ▼
┌──────────────────────┐
│  PredictionEngine    │
│  (your model v3.0)   │
└──────────┬───────────┘
           │
           │ returns
           ▼
┌──────────────────────┐
│  Analysis Results    │
│  JSON + Console      │
└──────────────────────┘
```

## Data Transformation Flow

```
INPUT CSV (UTC timestamps):
time                     | open    | high    | low     | close
2025-11-18T19:31:00Z    | 21500.5 | 21505.0 | 21498.0 | 21502.3

        ↓ Parse & Convert

DATAFRAME (NY timezone):
time                           | open    | high    | low     | close
2025-11-18 14:31:00-05:00     | 21500.5 | 21505.0 | 21498.0 | 21502.3

        ↓ Pass to Model

YOUR PREDICTION MODEL:
- Calculates reference levels
- Applies weights
- Determines bias
- Generates analysis

        ↓ Output

RESULTS:
{
  "bias": "BULLISH",
  "confidence": 45.67,
  "current_price": 21502.30,
  ...
}
```

## File Dependencies

```
extract_and_analyze.py
    │
    ├─ imports: instrument_identifier.py
    │           (from existing system)
    │
    ├─ imports: prediction_model_v3.py
    │           (your model)
    │
    └─ imports: pandas, numpy
                (standard libraries)
```

## Execution Flow Timeline

```
0.0s  ┌─ Start script
      │
0.1s  ├─ Identify instrument from filename
      │  "NQ_data.csv" → US100 (America/New_York)
      │
0.2s  ├─ Load CSV file
      │  Read 1440 rows
      │
0.3s  ├─ Parse timestamps
      │  Convert UTC → NY timezone
      │
0.4s  ├─ Validate data
      │  Check required columns
      │
0.5s  ├─ Pass to prediction model
      │  engine.analyze(df, timestamp)
      │
1.0s  ├─ Model calculates all levels
      │  14 always-available + 6 conditional
      │
1.5s  ├─ Apply weights & depreciation
      │  Normalize and calculate effective weights
      │
2.0s  ├─ Determine bias
      │  BULLISH: 52.34% vs BEARISH: 28.91%
      │
2.1s  ├─ Format output
      │  Console report + JSON file
      │
2.2s  └─ Complete ✓
```

## Usage Patterns

### Pattern 1: Single File Analysis
```bash
python extract_and_analyze.py NQ_today.csv
```
→ Analyzes one file, shows results

### Pattern 2: Batch Processing
```bash
for file in data/*.csv; do
    python extract_and_analyze.py "$file"
done
```
→ Analyzes multiple files in sequence

### Pattern 3: Specific Timestamp
```bash
python extract_and_analyze.py data.csv --timestamp "2025-11-19 14:30:00"
```
→ Analyzes at specific point in time

### Pattern 4: With Data Preview
```bash
python extract_and_analyze.py data.csv --show-data
```
→ Shows data sample before analysis

## Error Handling Flow

```
File exists? ──NO──> ERROR: File not found
     │
    YES
     │
     ▼
Required columns? ──NO──> ERROR: Missing columns
     │
    YES
     │
     ▼
Valid timestamps? ──NO──> ERROR: Invalid time format
     │
    YES
     │
     ▼
Instrument supported? ──NO──> WARNING: Using default
     │
    YES
     │
     ▼
Run analysis ──> SUCCESS ✓
```

## Key Concepts

### 1. Instrument Mapping
```
Filename Pattern    →  Detected  →  Mapped To  →  Timezone
"NQ_data.csv"       →  NQ        →  US100      →  America/New_York
"US100_1min.csv"    →  US100     →  US100      →  America/New_York
"UK100_data.csv"    →  UK100     →  UK100      →  Europe/London
```

### 2. Timezone Conversion
```
CSV Time (UTC)           →  Converted To (NY)         →  Used By Model
2025-11-18T19:31:00Z    →  2025-11-18 14:31:00-05:00 →  Reference levels
2025-11-19T00:00:00Z    →  2025-11-18 19:00:00-05:00 →  Session detection
2025-11-19T14:30:00Z    →  2025-11-19 09:30:00-05:00 →  NY Open calculation
```

### 3. Data Validation
```
Check 1: File exists           ✓
Check 2: CSV format valid      ✓
Check 3: Required columns      ✓ (time, open, high, low, close)
Check 4: Timestamps parseable  ✓
Check 5: Numeric price data    ✓
Check 6: Timezone convertible  ✓
```

## Integration Points

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  EXISTING SYSTEM (from earlier)                   │
│  ├─ config.py                                     │
│  ├─ instrument_identifier.py  ◄──┐               │
│  ├─ data_parser.py                │               │
│  ├─ session_analyzer.py           │               │
│  └─ reference_calculator.py       │               │
│                                    │               │
└────────────────────────────────────┼───────────────┘
                                     │
                                     │ reuses
                                     │
┌────────────────────────────────────┼───────────────┐
│                                    │               │
│  NEW EXTRACTION SCRIPT             │               │
│  extract_and_analyze.py  ──────────┘               │
│           │                                         │
│           ├─ identifies instrument                 │
│           ├─ loads & converts data                 │
│           └─ passes to prediction model            │
│                                                    │
└────────────────────────────────────┬───────────────┘
                                     │
                                     │ calls
                                     ▼
┌────────────────────────────────────────────────────┐
│                                                    │
│  YOUR PREDICTION MODEL                             │
│  prediction_model_v3.py                           │
│  ├─ PredictionEngine                              │
│  ├─ ReferenceLevel                                │
│  ├─ US100Instrument                               │
│  └─ OutputFormatter                               │
│                                                    │
└────────────────────────────────────────────────────┘
```

## Summary

**Simple**: One script, one command
**Complete**: Handles all data preparation
**Integrated**: Works with your existing model
**Automatic**: Detects instrument and timezone
**Reliable**: Validates data at each step

Just run:
```bash
python extract_and_analyze.py your_data.csv
```

And get your Prediction Model v3.0 analysis!

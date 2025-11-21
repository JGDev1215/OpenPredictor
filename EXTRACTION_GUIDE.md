# Data Extraction Script - Quick Guide

## Purpose

Simple script to extract price data from CSV files and pass it to your Prediction Model v3.0 for analysis.

## Files

1. **extract_and_analyze.py** - Main extraction script
2. **prediction_model_v3.py** - Your prediction model (v3.0)
3. **instrument_identifier.py** - Instrument detection (from previous system)

## Usage

### Basic Analysis

```bash
python extract_and_analyze.py your_data.csv
```

This will:
1. Identify the instrument from filename
2. Load and parse the CSV data
3. Convert to correct timezone
4. Pass to Prediction Model v3.0
5. Display analysis results
6. Save JSON output

### With Options

```bash
# Analyze specific timestamp
python extract_and_analyze.py data.csv --timestamp "2025-11-19 14:30:00"

# Show data preview
python extract_and_analyze.py data.csv --show-data
```

## Input Format

Your CSV must have these columns:
- `time` - ISO 8601 format (e.g., "2025-11-18T19:31:00Z")
- `open` - Opening price
- `high` - High price
- `low` - Low price  
- `close` - Closing price

Example:
```csv
time,open,high,low,close
2025-11-18T19:31:00Z,21500.5,21505.0,21498.0,21502.3
```

## Supported Instruments

The script automatically detects:
- **NQ**, **US100**, **NDX** → Mapped to US100 (NASDAQ-100)
- **ES** → S&P 500 Futures
- **UK100** → FTSE 100

Timezone is automatically applied based on instrument.

## Output

### Console Output
Full analysis report with:
- Directional bias (BULLISH/BEARISH/NEUTRAL)
- Confidence score
- Weight composition
- All reference levels with positions

### JSON File
Saved as: `prediction_result_{instrument}_{timestamp}.json`

Contains complete analysis data in structured format.

## Example

```bash
$ python extract_and_analyze.py NQ_1min_data.csv

============================================================
DATA EXTRACTION FOR PREDICTION MODEL v3.0
============================================================
✓ Identified instrument: US100
✓ Using timezone: America/New_York

Loading data from: NQ_1min_data.csv
✓ Loaded 1440 candles
✓ Date range: 2025-11-18 20:00:00-05:00 to 2025-11-19 14:30:00-05:00
✓ Latest price: 21502.30

✓ Analysis timestamp: 2025-11-19 14:30:00-05:00

============================================================
DATA READY FOR PREDICTION MODEL
============================================================
Instrument: US100
Timezone: America/New_York
Candles: 1440
Analysis timestamp: 2025-11-19 14:30:00-05:00
Current price: 21502.30

============================================================
PASSING TO PREDICTION MODEL...
============================================================

═══════════════════════════════════════════════════════════
                   ANALYSIS REPORT – v3.0
═══════════════════════════════════════════════════════════

Instrument:      US100 (NASDAQ-100 E-Mini Futures)
Timestamp:       November 19, 2025 @ 02:30 PM EST
Current Price:   21,502.30

────────────────────────────────────────────────────────────
DIRECTIONAL ANALYSIS
────────────────────────────────────────────────────────────

Bias:            BULLISH
Confidence:      45.67%

[... rest of analysis ...]
```

## What Happens Internally

1. **Instrument Identification**
   - Extracts instrument from filename
   - Maps to prediction model format (e.g., NQ → US100)
   - Determines timezone

2. **Data Loading**
   - Reads CSV file
   - Parses timestamps as UTC
   - Converts to instrument timezone
   - Validates required columns

3. **Data Preparation**
   - Creates timezone-aware DataFrame
   - Sets datetime as index
   - Prepares for prediction model

4. **Prediction Analysis**
   - Passes data to PredictionEngine
   - Calculates all reference levels
   - Applies weights and depreciation
   - Generates bias and confidence

5. **Output Generation**
   - Formats console report
   - Saves JSON file
   - Returns results

## Integration with Your Workflow

```python
# You can also import and use programmatically
from extract_and_analyze import DataExtractor

extractor = DataExtractor('your_data.csv')
instrument, timezone = extractor.identify_instrument()
df = extractor.load_and_parse()
df_prepared, timestamp = extractor.prepare_for_prediction()

# Now df_prepared is ready for your prediction model
# with correct timezone and format
```

## Troubleshooting

**"Could not identify instrument"**
- Make sure filename contains instrument code (NQ, US100, etc.)
- Script will still work but use default timezone

**"Missing required columns"**
- Verify CSV has: time, open, high, low, close
- Column names must be lowercase

**"Instrument US100 not supported"**
- Your prediction model currently only supports US100
- Add other instruments in prediction_model_v3.py

## Dependencies

```bash
pip install pandas numpy
```

That's it! The script handles all the complexity of:
- Instrument detection
- Timezone conversion
- Data validation
- Format preparation
- Passing to prediction model

Just point it at your CSV file and get analysis results.

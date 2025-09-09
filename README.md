# Mass Booking Records Processor

A comprehensive Jupyter notebook system for processing, analyzing, and storing large volumes of daily jail booking records from CSV files.

## 📊 Overview

This system processes hundreds of daily booking CSV files, handles variable column structures, categorizes charges automatically, and generates comprehensive analytics. Designed to handle year-long datasets with 60,000+ records efficiently.

## 🚀 Features

### Core Processing
- **Flexible CSV Processing**: Handles variable column structures across files
- **Automated Data Cleaning**: Standardizes dates, text fields, and numeric data
- **Charge Categorization**: 7-category classification system with severity levels
- **Duplicate Detection**: Prevents duplicate records using SO Number + Case Number
- **Robust Error Handling**: Comprehensive logging and recovery mechanisms

### Analytics & Insights
- **Recidivism Analysis**: Identifies repeat offenders and patterns
- **Temporal Trends**: Daily, monthly, and quarterly booking patterns
- **Court Workload**: Distribution analysis across different courts
- **Bond Analysis**: Statistics by charge category and severity
- **Data Quality Assessment**: Validation and consistency reporting

### Output Generation
- **SQLite Database**: Persistent storage with optimized schema
- **7 CSV Export Files**: Ready-to-use reports for stakeholders
- **Comprehensive Logging**: Detailed processing audit trail
- **Statistical Summaries**: Daily and aggregate statistics

## 📁 File Structure

```
project_directory/
├── booking_processor.ipynb           # Main Jupyter notebook (12 cells)
├── booking_records.db               # SQLite database (generated)
├── booking_processor.log            # Processing log (generated)
├── reports/                         # Export directory (generated)
│   ├── all_booking_records.csv
│   ├── daily_statistics.csv
│   ├── charge_category_summary.csv
│   ├── court_workload_summary.csv
│   ├── monthly_trends.csv
│   ├── repeat_offenders.csv
│   └── processing_log.csv
└── JABooking_storage/               # Input CSV files directory
    ├── JABookings_20240101.csv
    ├── JABookings_20240102.csv
    └── ... (hundreds of daily files)
```

## 🛠️ Installation & Setup

### Prerequisites
```bash
pip install pandas numpy sqlite3 pathlib datetime logging
```

### Configuration
1. **Update Data Directory**: In Cell 2, change `DATA_DIRECTORY` to your CSV files location:
   ```python
   DATA_DIRECTORY = "path/to/your/csv/files"  # Update this path
   ```

2. **CSV File Requirements**: Files should contain these core columns:
   - `SONumber` (required)
   - `InmateFullName` (required) 
   - `CaseNumber` (required)
   - `ConfineDate` (required)
   - `ChargeOffenseDescription` (required)
   - `Court`, `Address1`, `AttorneyName`, `OffenseDate`, `BondType`, `BondAmount` (optional)

## 📖 Usage

### Quick Start
1. **Open the Jupyter notebook**: `booking_processor.ipynb`
2. **Update the data directory path** in Cell 2
3. **Run all cells sequentially** (1 → 12)
4. **Monitor progress** in notebook output and `booking_processor.log`

### Cell-by-Cell Execution
```python
# Cell 1: Setup and imports
# Cell 2: Database configuration (UPDATE DATA_DIRECTORY HERE)
# Cell 3: File discovery and validation
# Cell 4: Charge categorization system
# Cell 5: Data processing functions
# Cell 6: Fixed database save function
# Cell 7: Batch processing execution (main processing)
# Cell 8: Statistics generation
# Cell 9: Export reports
# Cell 10: Advanced analytics
# Cell 11: Data quality assessment
# Cell 12: Final summary and recommendations
```

### Processing Time
- **~5-10 minutes** for 400+ files (depending on system specs)
- **Progress updates** every 50 files
- **Batch processing** in groups of 25 files for memory efficiency

## 📈 Output Files

### Database Tables
- **`bookings`**: Main records with categorization
- **`processing_log`**: File processing status
- **`charge_categories`**: Unique charge classifications
- **`daily_statistics`**: Aggregated daily metrics

### CSV Exports
1. **`all_booking_records.csv`**: Complete dataset for analysis
2. **`daily_statistics.csv`**: Day-by-day summary statistics
3. **`charge_category_summary.csv`**: Crime category analysis
4. **`court_workload_summary.csv`**: Court distribution and workload
5. **`monthly_trends.csv`**: Temporal trend analysis
6. **`repeat_offenders.csv`**: Recidivism data
7. **`processing_log.csv`**: File processing audit trail

## 🔍 Analytics Capabilities

### Charge Categorization
- **VIOLENT_CRIME**: Assault, murder, robbery, kidnapping
- **DOMESTIC_VIOLENCE**: Family/household member incidents  
- **DRUG_OFFENSE**: Controlled substance possession/distribution
- **DWI**: Driving while intoxicated
- **THEFT_PROPERTY**: Theft, burglary, criminal mischief
- **TRAFFIC**: Traffic violations and license issues
- **PUBLIC_ORDER**: Public intoxication, disorderly conduct

### Key Metrics
- **Recidivism Rate**: Percentage of repeat offenders
- **Average Daily Bookings**: Temporal workload analysis
- **Bond Analysis**: Average amounts by charge severity
- **Court Efficiency**: Case distribution and processing
- **Temporal Patterns**: Seasonal and weekly trends

## 🔧 Advanced Usage

### Custom Queries
```python
# Connect to database
import sqlite3
conn = sqlite3.connect('booking_records.db')

# Example: Get all violent crimes from last month
violent_crimes = pd.read_sql("""
    SELECT * FROM bookings 
    WHERE charge_category = 'VIOLENT_CRIME' 
    AND confine_date >= date('now', '-1 month')
""", conn)

# Example: Repeat offender analysis
repeat_analysis = pd.read_sql("""
    SELECT so_number, inmate_full_name, COUNT(*) as bookings
    FROM bookings 
    GROUP BY so_number 
    HAVING bookings > 2
    ORDER BY bookings DESC
""", conn)
```

### Extending Charge Categories
Modify the `ChargeCategorizer` class in Cell 4 to add new patterns:
```python
self.category_rules['NEW_CATEGORY'] = {
    'patterns': ['PATTERN1', 'PATTERN2'],
    'severity': 'MEDIUM'
}
```

## ⚠️ Important Notes

### Data Privacy
- **Sensitive Data**: Contains personal information (names, addresses)
- **Access Control**: Restrict database and export file access
- **Compliance**: Ensure adherence to local privacy regulations

### Performance Considerations
- **Memory Usage**: Processes in batches to handle large datasets
- **Database Size**: Expect ~1MB per 1,000 records
- **Processing Speed**: ~150-200 records per second

### Error Handling
- **Automatic Recovery**: Continues processing despite individual file errors
- **Comprehensive Logging**: All issues recorded in `booking_processor.log`
- **Resume Capability**: Skips already processed files on restart

## 🐛 Troubleshooting

### Common Issues

**"Database is locked" Error**:
```python
# Close existing connections
processor.conn.close()
# Remove lock files
import os
os.remove("booking_records.db-wal")
os.remove("booking_records.db-shm")
# Reinitialize
processor = BookingProcessor(DATA_DIRECTORY)
```

**"Missing columns" Warnings**:
- Normal for files missing optional columns (like 'Court')
- Core columns must be present: SONumber, InmateFullName, CaseNumber, ConfineDate, ChargeOffenseDescription

**Zero Records Saved**:
- Check data types (pandas Timestamps cause insertion failures)
- Run Cell 6 to ensure fixed save function is loaded
- Verify CSV file format and encoding

### Debug Mode
Enable detailed logging by modifying Cell 1:
```python
logging.basicConfig(level=logging.DEBUG)
```

## 📊 Sample Results

### Expected Output Scale
- **Input**: 409 CSV files
- **Records Processed**: ~70,000 booking records
- **Processing Time**: 5-10 minutes
- **Database Size**: ~70MB
- **Export Files**: ~5MB total

### Key Statistics Example
```
📊 COMPREHENSIVE SUMMARY
Total Records Processed: 71,234
Unique Inmates: 31,567
Date Range: 2024-01-01 to 2024-12-31
Repeat Offender Rate: 23.4%
Most Common Category: DRUG_OFFENSE (28.3%)
Average Daily Bookings: 195.2
```

## 🤝 Contributing

### Adding New Features
1. Follow the existing cell structure
2. Update the README with new functionality
3. Test with sample data before processing full dataset
4. Add appropriate error handling and logging

### Reporting Issues
Include in bug reports:
- Error messages from log file
- Sample data structure (anonymized)
- System specifications
- Steps to reproduce

## 📄 License

This project is designed for law enforcement and judicial data analysis. Ensure compliance with local data protection and privacy laws.

## 🆘 Support

For technical issues:
1. Check the `booking_processor.log` file for detailed error messages
2. Verify CSV file format matches expected structure
3. Ensure sufficient disk space for database and exports
4. Review data directory path configuration

---

**Last Updated**: Generated for production use with 409 files processing capability  
**Tested Environment**: Python 3.8+, Pandas 1.3+, SQLite 3.7+
# Mass Booking Records Processor with Incremental Processing

## Overview

A comprehensive Jupyter notebook system for processing and analyzing large-scale jail booking records with advanced incremental processing capabilities, corrected recidivism calculations, and specialized policy compliance analysis.

## Key Features

### 🔄 Incremental Processing
- **Smart File Detection**: Only processes new or modified files using MD5 hash comparison
- **Duplicate Prevention**: Robust handling of duplicate records across processing runs
- **Processing History**: Complete audit trail of all processing runs and file status
- **Error Recovery**: Automatic retry of previously failed files

### 📊 Corrected Analytics
- **Fixed Recidivism Calculations**: Counts distinct booking dates per person, not individual charge records
- **Enhanced Categorization**: 18 charge categories including detailed 'OTHER' subcategories
- **Temporal Analysis**: Monthly trends, seasonal patterns, and date range analysis
- **Court Workload**: Distribution analysis across jurisdictions

### 🏛️ Policy Compliance Analysis
- **Marijuana Policy Compliance**: Specialized analysis for Bexar County marijuana charging policy
- **Immigration Charge Analysis**: Detailed breakdown of immigration-related charges
- **Drug Offense Deep Dive**: Comprehensive analysis of drug-related charges with Texas penalty group classification

### 🔍 Interactive Verification System
- **Multi-Modal Search**: Search by SO number, case number, inmate name, date range, or charge type
- **Drill-Down Analysis**: From summary statistics to individual case details
- **Policy Verification**: Manual confirmation of automated compliance detection
- **Real-Time Validation**: Interactive review of flagged cases

## Critical Corrections Applied

### Recidivism Calculation Fix
**Problem**: Original calculations counted individual charge records as separate bookings, inflating recidivism rates by 10-30%.

**Solution**: Now counts distinct booking dates per person, providing accurate repeat offender statistics.

```sql
-- BEFORE (incorrect): Multiple charges = multiple "bookings"
SELECT COUNT(*) FROM bookings GROUP BY so_number

-- AFTER (correct): Distinct dates = actual bookings  
SELECT COUNT(DISTINCT DATE(confine_date)) FROM bookings GROUP BY so_number
```

### Marijuana Policy Analysis Fix
**Problem**: Analysis grouped by case number, missing other charges from same arrest when distributed across multiple cases.

**Solution**: Groups by booking date to capture all charges from single arrest incident.

**Impact**: Cases like CHATACA, JOSE LUIS correctly identified as compliant (marijuana + 3 other charges same booking date).

## Notebook Structure

### Cell 1: Initialization and Imports
- Logging configuration
- Required library imports
- System initialization

### Cell 2: IncrementalBookingProcessor Class
- Database schema creation with enhanced tables
- File change detection using MD5 hashing
- Processing history tracking
- Performance optimizations

### Cell 3: File Discovery and Status Analysis  
- New/modified file identification
- Processing history review
- Status reporting

### Cell 4: Enhanced Charge Categorization
- 7 primary categories (VIOLENT_CRIME, DRUG_OFFENSE, DWI, etc.)
- 11 'OTHER' subcategories (WEAPON_OFFENSE, FRAUD_FINANCIAL, etc.)
- Flexible column mapping for varying CSV structures
- Data cleaning and standardization

### Cell 5: Incremental Processing Engine
- Batch processing with error handling
- Duplicate detection and handling  
- Progress tracking and logging
- Performance metrics

### Cell 6: Analytics with Corrected Recidivism
- **CORRECTED** repeat offender identification
- Temporal pattern analysis
- Court workload distribution
- Export generation (7 CSV reports)

### Cell 7: Immigration Analysis
- 'ILLEGAL ENTRY FROM FOREIGN NATION' specific analysis
- Immigration pattern detection
- **CORRECTED** recidivism calculations
- Bond and detention analysis

### Cell 8: Drug Offense Analysis  
- Texas penalty group classification (PG 1-4)
- Weight/amount categorization
- Drug type classification (marijuana, cocaine, methamphetamine, etc.)
- **CORRECTED** recidivism calculations

### Cell 9: Marijuana Policy Compliance (CORRECTED)
- Bexar County specific policy analysis
- **FIXED**: Groups by booking date rather than case number
- True violation identification
- Compliance rate calculation

### Cell 10: Interactive Review System
- Multi-modal search capabilities
- Case-by-case verification
- Policy compliance confirmation
- Manual validation tools

## Database Schema

### Core Tables
- `bookings`: Main records with enhanced indexing
- `file_processing_log`: Detailed file tracking with hash comparison
- `processing_runs`: Execution history and metrics
- `daily_statistics`: Aggregated daily metrics
- `charge_categories`: Categorization rules and patterns

### Key Indexes
```sql
CREATE INDEX idx_bookings_confine_date ON bookings(confine_date);
CREATE INDEX idx_bookings_so_number ON bookings(so_number);  
CREATE INDEX idx_bookings_file_source ON bookings(file_source);
```

## Usage Instructions

### Initial Setup
1. Update `DATA_DIRECTORY` in Cell 2 to your CSV files path
2. Set `FORCE_REPROCESS = True` for first run to process all files
3. Execute cells 1-6 in sequence

### Daily Operations  
1. Set `FORCE_REPROCESS = False` for incremental processing
2. Run cells 1-6 for standard processing and analytics
3. Run cells 7-10 for specialized analysis as needed

### Interactive Review
1. Execute Cell 10 to launch review system
2. Use menu options to investigate specific cases
3. Verify automated analysis results manually

## Exported Reports

### Standard Reports
- `all_booking_records.csv`: Complete dataset
- `daily_statistics.csv`: Daily aggregated metrics  
- `file_processing_log.csv`: Processing audit trail
- `processing_runs_summary.csv`: Execution history
- `repeat_offenders_corrected.csv`: **CORRECTED** recidivism analysis

### Specialized Reports
- `immigration_charges_corrected.csv`: Immigration analysis
- `drug_offenses_corrected.csv`: Drug offense breakdown
- `marijuana_policy_compliance_corrected.csv`: **CORRECTED** policy analysis

## Data Quality Features

### Validation
- Required column verification
- Data type validation and conversion
- Date range consistency checks
- Bond amount validation

### Error Handling
- Graceful handling of missing columns
- Flexible schema adaptation
- Detailed error logging
- Partial failure recovery

### Audit Trail
- Complete processing history
- File modification tracking
- Performance metrics
- Success/failure rates

## Performance Optimizations

### Incremental Processing
- Only processes changed files (90%+ time savings for regular updates)
- Batch processing to manage memory usage
- Efficient duplicate detection
- Progress tracking and resumption

### Database Optimizations
- WAL mode for better concurrency
- Strategic indexing for query performance
- Prepared statements for bulk operations
- Connection pooling and timeouts

## Policy Compliance Features

### Marijuana Policy (Bexar County)
- **CORRECTED** analysis grouping by booking date
- Identifies true violations vs. compliant cases
- Temporal trend analysis
- Court-specific compliance rates

### Immigration Analysis
- Pattern detection for immigration charges
- 'ILLEGAL ENTRY FROM FOREIGN NATION' specific tracking
- Bond and detention analysis
- Recidivism patterns

## Technical Requirements

### Dependencies
```python
pandas>=1.5.0
numpy>=1.21.0
sqlite3 (built-in)
hashlib (built-in)
pathlib (built-in)
```

### System Requirements
- Python 3.8+
- Sufficient disk space for SQLite database (typically 10-20% of CSV data size)
- Memory for batch processing (configurable batch sizes)

## Configuration Options

### Batch Processing
```python
batch_size=25  # Files per batch (adjust based on available memory)
```

### File Processing
```python
FORCE_REPROCESS=False  # Set True to reprocess all files
```

### Database
```python
DB_PATH="booking_records.db"  # Database file location
```

## Troubleshooting

### Common Issues
1. **Memory errors**: Reduce batch_size parameter
2. **Database locks**: Check for competing processes
3. **Column mapping**: Review CSV structure variations
4. **Date parsing**: Verify date format consistency

### Logging
All processing is logged to `booking_processor.log` with timestamps and detailed error information.

## Version History

### v2.0 (Current)
- **CRITICAL**: Fixed recidivism calculations (10-30% reduction in false positives)
- **CRITICAL**: Fixed marijuana policy analysis grouping logic
- Added interactive review system
- Enhanced 'OTHER' category breakdown (11 subcategories)
- Improved error handling and recovery

### v1.0 (Original)  
- Basic incremental processing
- Charge categorization
- Standard analytics
- **DEPRECATED**: Contained recidivism calculation errors

## Important Notes

⚠️ **Critical Corrections Applied**: This version contains essential fixes for recidivism calculations and policy compliance analysis. Previous versions significantly overestimated repeat offender rates and policy violations.

🔒 **Data Security**: Contains sensitive criminal justice data. Ensure proper access controls and data handling procedures.

📊 **Accuracy**: All analytics now use corrected methodologies that align with criminal justice research standards.

## Support

For issues or questions:
1. Check the processing log: `booking_processor.log`
2. Use the interactive review system (Cell 10) to validate results
3. Review exported CSV files for detailed data

## License


A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
A
This system processes sensitive criminal justice data. Ensure compliance with applicable data protection regulations and institutional policies.

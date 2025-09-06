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

# Bill Generator

A Node.js application that generates PDF bills/ledger statements from CSV files with automatic balance calculations.

## Features

- **CSV Input**: Read transaction data from CSV files
- **PDF Output**: Generate professional PDF bills with company header
- **Ledger Format**: Display Date, Particulars, Voucher Type, Voucher No., Debit, Credit columns
- **Balance Calculations**: Automatic opening and closing balance calculations
- **Customizable Header**: Company name and address in the header
- **Professional Formatting**: Clean layout with proper spacing and alignment

## Project Structure

```
BillGenerator/
├── package.json          # Project dependencies and scripts
├── index.js             # Main application file
├── data.csv             # Sample CSV input file
├── README.md            # This file
└── bill_output.pdf      # Generated PDF output (created after running)
```

## Installation

1. Install dependencies:
```bash
npm install
```

## Usage

### Basic Usage
```bash
npm start
```

This will read from `data.csv` and generate `bill_output.pdf`.

### Custom Input/Output Files
```bash
node index.js <input-csv-path> [output-pdf-path]
```

Example:
```bash
node index.js transactions.csv output.pdf
```

## CSV File Format

Your CSV file should have the following columns:

| Column | Description | Example |
|--------|-------------|---------|
| Date | Transaction date | 01-01-2026 |
| Particulars | Description of transaction | Cash Received |
| VoucherType | Type of voucher | Receipt, Payment, Invoice, Bill |
| VoucherNo | Voucher number | R001, P001 |
| Debit | Debit amount (leave empty for credit) | 5000 |
| Credit | Credit amount (leave empty for debit) | 1500 |

### Example CSV:
```csv
Date,Particulars,VoucherType,VoucherNo,Debit,Credit
,Opening Balance,,, 1000,
01-01-2026,Cash Received,Receipt,R001, 5000,
02-01-2026,Rent Paid,Payment,P001,, 1500
```

**Note**: The first row with "Opening Balance" in Particulars is used as the starting balance.

## Customization

Edit the `CONFIG` object in `index.js` to customize:

- `companyName`: Your company name
- `companyAddress`: Your company address
- `fontSize`: Font sizes for different elements
- `columnWidths`: Width of each column in the PDF

Example:
```javascript
const CONFIG = {
  companyName: 'ABC Corporation',
  companyAddress: '123 Business St, New York, NY 10001',
  // ... other settings
};
```

## Balance Calculation

- **Opening Balance**: Extracted from the first row where Particulars contains "Opening"
- **Closing Balance**: Opening Balance + Sum of (Debit - Credit) for all transactions

## Output

The generated PDF will include:
- Company header with name and address
- Generated date
- Opening balance
- Detailed transaction table with all columns
- Closing balance
- Professional formatting with lines and alignment

## Requirements

- Node.js (v12 or higher)
- npm or yarn

## Dependencies

- `pdfkit`: PDF generation
- `csv-parse`: CSV parsing

## License

ISC

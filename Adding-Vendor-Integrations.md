# Adding Vendor Integrations

This guide explains how to add support for new network equipment vendors to OTP Manager.

## Overview

OTP Manager uses a vendor parser framework that allows you to add support for importing OTP codes from different network equipment vendors. Each vendor parser is responsible for:

1. Parsing vendor-specific file formats (PDF, CSV, Excel, etc.)
2. Extracting OTP/voucher codes from the file
3. Validating code format
4. Returning an array of codes to import

## Prerequisites

Before adding a vendor integration:

- Set up the [development environment](Development-Setup)
- Understand the [architecture](Architecture-Overview)
- Have sample export files from the vendor
- Know the file format structure

## Parser Architecture

### VendorParser Interface

All parsers implement this interface:

```typescript
interface VendorParser {
  /**
   * Unique vendor identifier
   * Use kebab-case: 'vendor-name'
   */
  vendor: string;

  /**
   * Parse a file buffer and extract OTP codes
   * @param file - The file buffer
   * @returns Array of OTP codes
   * @throws Error if parsing fails
   */
  parse(file: Buffer): Promise<string[]>;

  /**
   * Validate extracted codes
   * @param codes - Array of codes to validate
   * @returns true if all codes are valid
   */
  validate(codes: string[]): boolean;
}
```

### Example: TP-Link Omada Parser

```typescript
// packages/backend/src/parsers/omada.parser.ts
import pdfParse from 'pdf-parse';

export class OmadaParser implements VendorParser {
  vendor = 'tp-link-omada';

  async parse(file: Buffer): Promise<string[]> {
    try {
      // Parse PDF to text
      const pdfData = await pdfParse(file);
      const text = pdfData.text;

      // Extract voucher codes using regex
      const codeRegex = /\b([A-Z0-9]{4}-[A-Z0-9]{4}-[A-Z0-9]{4})\b/g;
      const matches = text.match(codeRegex);

      if (!matches || matches.length === 0) {
        throw new Error('No voucher codes found in PDF');
      }

      // Remove duplicates
      const uniqueCodes = [...new Set(matches)];

      return uniqueCodes;
    } catch (error) {
      throw new Error(`Failed to parse Omada PDF: ${error.message}`);
    }
  }

  validate(codes: string[]): boolean {
    // Validate each code format
    const codePattern = /^[A-Z0-9]{4}-[A-Z0-9]{4}-[A-Z0-9]{4}$/;

    return codes.every(code => codePattern.test(code));
  }
}
```

## Step-by-Step Guide

### Step 1: Analyze Vendor Export Format

1. **Obtain sample files** from the vendor
2. **Identify the format**: PDF, CSV, Excel, JSON, etc.
3. **Locate the codes** in the file structure
4. **Understand the pattern**: How are codes formatted?
5. **Note any metadata**: Dates, expiration, usage limits, etc.

#### Example Analysis

```
Vendor: UniFi Network
Format: CSV export
Structure:
  - Header row with column names
  - Codes in column "voucher_code"
  - Additional columns: created, expires, quota
Pattern: 5 groups of 5 characters, separated by dashes
Example: ABCDE-12345-FGHIJ-67890-KLMNO
```

### Step 2: Choose Parser Dependencies

Based on the file format:

```bash
# For PDF files
yarn workspace @otpshare/backend add pdf-parse

# For CSV files
yarn workspace @otpshare/backend add csv-parser

# For Excel files
yarn workspace @otpshare/backend add xlsx

# For XML files
yarn workspace @otpshare/backend add fast-xml-parser
```

### Step 3: Create Parser File

Create a new file in `packages/backend/src/parsers/`:

```bash
touch packages/backend/src/parsers/unifi.parser.ts
```

### Step 4: Implement the Parser

```typescript
// packages/backend/src/parsers/unifi.parser.ts
import csv from 'csv-parser';
import { Readable } from 'stream';
import type { VendorParser } from './types';

export class UniFiParser implements VendorParser {
  vendor = 'unifi-network';

  async parse(file: Buffer): Promise<string[]> {
    return new Promise((resolve, reject) => {
      const codes: string[] = [];
      const stream = Readable.from(file);

      stream
        .pipe(csv())
        .on('data', (row) => {
          // Extract code from the row
          const code = row.voucher_code?.trim();
          if (code) {
            codes.push(code);
          }
        })
        .on('end', () => {
          if (codes.length === 0) {
            reject(new Error('No voucher codes found in CSV'));
          } else {
            // Remove duplicates
            const uniqueCodes = [...new Set(codes)];
            resolve(uniqueCodes);
          }
        })
        .on('error', (error) => {
          reject(new Error(`Failed to parse UniFi CSV: ${error.message}`));
        });
    });
  }

  validate(codes: string[]): boolean {
    // UniFi voucher format: XXXXX-XXXXX-XXXXX-XXXXX-XXXXX
    const pattern = /^[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}-[A-Z0-9]{5}$/;
    return codes.every(code => pattern.test(code));
  }
}
```

### Step 5: Register the Parser

Add your parser to the parser registry:

```typescript
// packages/backend/src/parsers/index.ts
import { OmadaParser } from './omada.parser';
import { UniFiParser } from './unifi.parser';
import type { VendorParser } from './types';

// Registry of all available parsers
const parsers: VendorParser[] = [
  new OmadaParser(),
  new UniFiParser(), // Add your parser here
];

/**
 * Get parser for a specific vendor
 */
export const getParser = (vendor: string): VendorParser | undefined => {
  return parsers.find(p => p.vendor === vendor);
};

/**
 * Get all available vendor identifiers
 */
export const getAvailableVendors = (): string[] => {
  return parsers.map(p => p.vendor);
};
```

### Step 6: Add Frontend Support

Update the import modal to include your vendor:

```typescript
// packages/frontend/src/components/AdminPage/OTPManagementTab/ImportTypeSelector.tsx

const vendorOptions = [
  { value: 'tp-link-omada', label: 'TP-Link Omada' },
  { value: 'unifi-network', label: 'UniFi Network' }, // Add here
  // ... more vendors
];
```

### Step 7: Write Tests

Create tests for your parser:

```typescript
// packages/backend/src/parsers/__tests__/unifi.parser.test.ts
import { UniFiParser } from '../unifi.parser';
import * as fs from 'fs';
import * as path from 'path';

describe('UniFiParser', () => {
  let parser: UniFiParser;

  beforeEach(() => {
    parser = new UniFiParser();
  });

  describe('parse', () => {
    it('should extract codes from valid CSV', async () => {
      const csvBuffer = Buffer.from(`
voucher_code,created,expires,quota
ABCDE-12345-FGHIJ-67890-KLMNO,2024-01-01,2024-12-31,1GB
PQRST-09876-UVWXY-54321-ZABCD,2024-01-01,2024-12-31,1GB
      `);

      const codes = await parser.parse(csvBuffer);

      expect(codes).toHaveLength(2);
      expect(codes).toContain('ABCDE-12345-FGHIJ-67890-KLMNO');
      expect(codes).toContain('PQRST-09876-UVWXY-54321-ZABCD');
    });

    it('should handle empty CSV', async () => {
      const csvBuffer = Buffer.from('voucher_code\n');

      await expect(parser.parse(csvBuffer)).rejects.toThrow(
        'No voucher codes found'
      );
    });

    it('should remove duplicate codes', async () => {
      const csvBuffer = Buffer.from(`
voucher_code
ABCDE-12345-FGHIJ-67890-KLMNO
ABCDE-12345-FGHIJ-67890-KLMNO
      `);

      const codes = await parser.parse(csvBuffer);

      expect(codes).toHaveLength(1);
    });
  });

  describe('validate', () => {
    it('should validate correct format', () => {
      const codes = ['ABCDE-12345-FGHIJ-67890-KLMNO'];
      expect(parser.validate(codes)).toBe(true);
    });

    it('should reject invalid format', () => {
      const codes = ['INVALID-CODE'];
      expect(parser.validate(codes)).toBe(false);
    });
  });
});
```

### Step 8: Add Sample Files

Add sample files to `packages/backend/src/parsers/__tests__/fixtures/`:

```
fixtures/
├── unifi-sample.csv
├── omada-sample.pdf
└── ...
```

Use these in your tests to verify real-world parsing.

### Step 9: Document the Integration

Create a wiki page for your vendor:

```markdown
# UniFi Network Integration

Guide for importing vouchers from UniFi Network Controller.

## Prerequisites
- UniFi Network Controller
- Generated vouchers

## Step 1: Export Vouchers
1. Log in to UniFi Network Controller
2. Navigate to Guest Control > Vouchers
3. Select vouchers to export
4. Click Export > CSV
5. Save the CSV file

## Step 2: Import to OTP Manager
1. Go to Admin Dashboard > OTP Management
2. Click Import OTPs
3. Select "Voucher Export"
4. Choose "UniFi Network" as vendor
5. Upload the CSV file
6. Click Import

...
```

### Step 10: Test End-to-End

1. **Run the backend**
   ```bash
   yarn workspace @otpshare/backend dev
   ```

2. **Run the frontend**
   ```bash
   yarn workspace @otpshare/frontend dev
   ```

3. **Test the import flow**
   - Log in as admin
   - Navigate to OTP Management
   - Try importing a sample file
   - Verify codes are extracted correctly
   - Check for errors in console

## Best Practices

### Error Handling

```typescript
async parse(file: Buffer): Promise<string[]> {
  try {
    // Parsing logic
  } catch (error) {
    // Provide helpful error messages
    if (error.code === 'ENOENT') {
      throw new Error('File not found');
    }
    if (error.message.includes('password')) {
      throw new Error('File is password protected');
    }
    // Generic fallback
    throw new Error(`Failed to parse file: ${error.message}`);
  }
}
```

### Validation

```typescript
validate(codes: string[]): boolean {
  // Check for empty array
  if (!codes || codes.length === 0) {
    return false;
  }

  // Validate each code
  return codes.every(code => {
    // Check length
    if (code.length < 10 || code.length > 50) {
      return false;
    }

    // Check format
    if (!/^[A-Z0-9-]+$/.test(code)) {
      return false;
    }

    return true;
  });
}
```

### Performance

```typescript
// For large files, consider streaming
async parse(file: Buffer): Promise<string[]> {
  const codes: string[] = [];
  const BATCH_SIZE = 1000;

  // Process in batches to avoid memory issues
  for (let i = 0; i < data.length; i += BATCH_SIZE) {
    const batch = data.slice(i, i + BATCH_SIZE);
    const batchCodes = this.processBatch(batch);
    codes.push(...batchCodes);
  }

  return codes;
}
```

### Testing

```typescript
// Test with real files
it('should parse real vendor export', async () => {
  const filePath = path.join(__dirname, 'fixtures', 'vendor-export.csv');
  const fileBuffer = fs.readFileSync(filePath);

  const codes = await parser.parse(fileBuffer);

  expect(codes.length).toBeGreaterThan(0);
  expect(parser.validate(codes)).toBe(true);
});

// Test error cases
it('should handle corrupted files', async () => {
  const corruptedBuffer = Buffer.from('corrupted data');

  await expect(parser.parse(corruptedBuffer)).rejects.toThrow();
});
```

## Common File Formats

### PDF Files

```typescript
import pdfParse from 'pdf-parse';

async parse(file: Buffer): Promise<string[]> {
  const pdfData = await pdfParse(file);
  const text = pdfData.text;

  // Extract codes using regex
  const regex = /YOUR_CODE_PATTERN/g;
  const matches = text.match(regex);

  return matches || [];
}
```

### CSV Files

```typescript
import csv from 'csv-parser';
import { Readable } from 'stream';

async parse(file: Buffer): Promise<string[]> {
  return new Promise((resolve, reject) => {
    const codes: string[] = [];

    Readable.from(file)
      .pipe(csv())
      .on('data', (row) => codes.push(row.code_column))
      .on('end', () => resolve([...new Set(codes)]))
      .on('error', reject);
  });
}
```

### Excel Files

```typescript
import XLSX from 'xlsx';

async parse(file: Buffer): Promise<string[]> {
  const workbook = XLSX.read(file, { type: 'buffer' });
  const sheetName = workbook.SheetNames[0];
  const sheet = workbook.Sheets[sheetName];
  const data = XLSX.utils.sheet_to_json(sheet);

  return data.map(row => row.voucher_code).filter(Boolean);
}
```

### JSON Files

```typescript
async parse(file: Buffer): Promise<string[]> {
  const jsonData = JSON.parse(file.toString());

  // Extract codes from JSON structure
  return jsonData.vouchers.map(v => v.code);
}
```

## Troubleshooting

### Parser Not Found

**Issue**: "Vendor parser not found"

**Solution**: Ensure parser is registered in `parsers/index.ts`

### Parsing Errors

**Issue**: Codes not extracted correctly

**Solution**:
- Log the raw file content to inspect structure
- Test regex patterns with sample data
- Add debug logging to parser

### Validation Failures

**Issue**: Valid codes rejected

**Solution**:
- Review validation regex
- Check for extra whitespace (trim codes)
- Verify code format matches actual exports

## Submitting Your Parser

1. **Create a PR** with your parser
2. **Include**:
   - Parser implementation
   - Tests with sample files
   - Frontend integration
   - Wiki documentation
3. **Ensure**:
   - All tests pass
   - Linting passes
   - Documentation is complete

See [Contributing Guide](Contributing) for details.

## Related Documentation

- [Architecture Overview](Architecture-Overview)
- [Development Setup](Development-Setup)
- [Contributing Guide](Contributing)

## Need Help?

- [Ask in Discussions](https://github.com/gautamkrishnar/otpshare/discussions)
- [Open an Issue](https://github.com/gautamkrishnar/otpshare/issues/new)
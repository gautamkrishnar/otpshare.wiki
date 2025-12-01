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

### OTPParser Interface

All parsers implement this interface:

```typescript
interface OTPParser {
  /**
   * Display name for the parser
   * Example: 'TP-Link Omada', 'Plain Text'
   */
  name: string;

  /**
   * Parse a file buffer and extract OTP codes
   * @param data - The file buffer
   * @returns Array of OTP codes
   * @throws Error if parsing fails
   */
  parse(data: Buffer): Promise<string[]>;

  /**
   * Description of how to export/prepare files for this parser
   * Shown to users in the import dialog
   */
  description: string;

  /**
   * Supported file extensions
   * Example: ['.csv', '.txt']
   */
  fileExtensions: string[];

  /**
   * Supported MIME types
   * Example: ['text/csv', 'application/csv']
   */
  mimeTypes: string[];
}
```

### Example: TP-Link Omada Parser

See the complete implementation: [`TPLinkOmadaParser.ts`](https://github.com/gautamkrishnar/otpshare/blob/master/packages/backend/src/parsers/TPLinkOmadaParser.ts)

## Step-by-Step Guide

### Step 1: Analyze Vendor Export Format

1. **Obtain sample files** from the vendor
2. **Identify the format**: PDF, CSV, Excel, JSON, etc.
3. **Locate the codes** in the file structure
4. **Understand the pattern**: How are codes formatted?
5. **Note any metadata**: Dates, expiration, usage limits, etc.

#### Example Analysis

```
Vendor: [Your Vendor Name]
Format: [PDF/CSV/Excel/JSON]
Structure:
  - [Describe file structure]
  - [Where codes are located]
  - [Any additional columns/metadata]
Pattern: [Code format pattern]
Example: [Sample code]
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
touch packages/backend/src/parsers/[vendor-name].parser.ts
```

### Step 4: Implement the Parser

Implement the `OTPParser` interface for your vendor. Use the appropriate file parsing library based on your vendor's export format (see [Common File Formats](#common-file-formats) section below).

```typescript
// packages/backend/src/parsers/YourVendorParser.ts
import type { OTPParser } from './types';

export class YourVendorParser implements OTPParser {
  name = 'Your Vendor Name';

  description = `How to export codes from Your Vendor:

1. Step-by-step instructions
2. How to access the export feature
3. What format to choose
4. Where to find the exported file

Note: Additional helpful information for users.`;

  fileExtensions = ['.csv'];  // Supported file extensions
  mimeTypes = ['text/csv', 'application/csv'];  // Supported MIME types

  async parse(data: Buffer): Promise<string[]> {
    try {
      // 1. Parse the file using appropriate library
      // 2. Extract codes from parsed data
      // 3. Remove duplicates
      // 4. Return array of codes

      const codes: string[] = [];
      // Your parsing logic here

      if (codes.length === 0) {
        throw new Error('No codes found in file');
      }

      return [...new Set(codes)];  // Remove duplicates
    } catch (error) {
      throw new Error(`Failed to parse file: ${error instanceof Error ? error.message : 'Unknown error'}`);
    }
  }
}
```

### Step 5: Register the Parser

Add your parser to the `ParserFactory`:

```typescript
// packages/backend/src/parsers/ParserFactory.ts
import { PlainTextParser } from './PlainTextParser';
import { TPLinkOmadaParser } from './TPLinkOmadaParser';
import { YourVendorParser } from './YourVendorParser';
import type { OTPParser } from './types';
import { VendorType } from './types';

export class ParserFactory {
  static getParser(vendorType: VendorType): OTPParser {
    switch (vendorType) {
      case VendorType.PLAIN_TEXT:
        return new PlainTextParser();
      case VendorType.TPLINK_OMADA:
        return new TPLinkOmadaParser();
      case VendorType.YOUR_VENDOR:  // Add your vendor type
        return new YourVendorParser();
      default:
        throw new Error(`Unsupported vendor type: ${vendorType}`);
    }
  }
}
```

Also add your vendor type to the enum:

```typescript
// packages/shared/src/index.ts
export enum VendorType {
  PLAIN_TEXT = 'plain_text',
  TPLINK_OMADA = 'tplink_omada',
  YOUR_VENDOR = 'your_vendor',  // Add your vendor type here
}
```

### Step 6: Frontend Integration

The frontend automatically queries available parsers from the backend and displays them in the import dialog. You don't need to manually update the frontend - the parser metadata (name, description, file extensions) is fetched from your parser implementation and displayed automatically.

### Step 7: Write Tests

Create tests for your parser:

```typescript
// packages/backend/src/parsers/__tests__/[vendor-name].parser.test.ts
import { YourVendorParser } from '../[vendor-name].parser';

describe('YourVendorParser', () => {
  let parser: YourVendorParser;

  beforeEach(() => {
    parser = new YourVendorParser();
  });

  describe('parse', () => {
    it('should extract codes from valid file', async () => {
      const fileBuffer = Buffer.from('/* your test file content */');
      const codes = await parser.parse(fileBuffer);

      expect(codes).toHaveLength(/* expected count */);
      expect(codes).toContain('/* expected code */');
    });

    it('should handle empty files', async () => {
      const emptyBuffer = Buffer.from('');
      await expect(parser.parse(emptyBuffer)).rejects.toThrow();
    });

    it('should remove duplicate codes', async () => {
      // Test with duplicate codes
      // Verify only unique codes returned
    });
  });
});
```

### Step 8: Add Sample Files

Add sample export files to `packages/backend/src/parsers/__tests__/fixtures/`:

```
fixtures/
├── [vendor-name]-sample.[extension]
├── omada-sample.pdf
└── ...
```

Use actual export files from your vendor to verify real-world parsing.

### Step 9: Document the Integration

Create a wiki page documenting how users can export codes from your vendor and import them into OTP Manager:

**Include:**
- Prerequisites (vendor software/hardware requirements)
- Step-by-step export instructions from vendor
- Step-by-step import instructions in OTP Manager
- Troubleshooting common issues
- Screenshots if helpful

See the [TP-Link Omada Integration](TP‐Link-Omada-Integration) page as an example.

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

### Code Validation

Validate codes within your `parse()` method to ensure only valid codes are returned:

```typescript
async parse(data: Buffer): Promise<string[]> {
  const codes: string[] = [];

  // ... parsing logic ...

  // Validate codes before returning
  const validCodes = codes.filter(code => {
    // Check length
    if (code.length < 6 || code.length > 8) {
      return false;
    }

    // Check format (6-8 digits for this example)
    return /^\d{6,8}$/.test(code);
  });

  return [...new Set(validCodes)];  // Remove duplicates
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
  // Verify codes are in expected format
  codes.forEach(code => {
    expect(code).toMatch(/^\d{6,8}$/);  // Adjust pattern for your format
  });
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

**Always use the `csv-parser` library for CSV files** - it provides robust parsing with header support, proper handling of quoted values, and stream-based processing.

```typescript
import csv from 'csv-parser';
import { Readable } from 'stream';

async parse(file: Buffer): Promise<string[]> {
  return new Promise((resolve, reject) => {
    const rows: Array<Record<string, string>> = [];

    Readable.from(file)
      .pipe(csv())
      .on('data', (row) => {
        rows.push(row);
      })
      .on('end', () => {
        const codes: string[] = [];

        for (const row of rows) {
          // Access columns by header name
          const code = row.Code?.trim();
          const status = row.Status?.trim();

          // Apply filtering and validation
          if (code && status !== 'Expired') {
            codes.push(code);
          }
        }

        // Remove duplicates
        resolve([...new Set(codes)]);
      })
      .on('error', reject);
  });
}
```

**Benefits of csv-parser:**
- Automatic header parsing - access columns by name
- Proper handling of quoted values and special characters
- Stream-based processing for memory efficiency
- Well-tested and widely used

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
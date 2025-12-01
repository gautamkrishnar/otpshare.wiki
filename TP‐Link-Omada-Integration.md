# TP-Link Omada Integration

OTP Manager provides native integration with TP-Link Omada Controller, allowing you to import guest portal vouchers directly from CSV exports.

## Overview

The TP-Link Omada integration automatically parses CSV voucher exports from the Omada Controller and extracts voucher codes for use in OTP Manager. This is particularly useful for managing guest WiFi access codes.

## Prerequisites

- TP-Link Omada Controller (Hardware or Software Controller)
- Admin access to Omada Controller
- Admin access to OTP Manager
- Generated vouchers in your Omada Controller

## Step 1: Generate Vouchers in Omada Controller

If you haven't already created vouchers:

1. Log in to your TP-Link Omada Controller
2. Navigate to **Hotspot** > **Voucher Manager**
3. Click **Create Voucher**
4. Configure voucher settings:
   - **Voucher Type**: Single or Multi-use
   - **Quantity**: Number of vouchers to generate
   - **Duration**: How long vouchers remain valid
   - **Bandwidth**: Optional bandwidth limits
   - **Traffic Quota**: Optional data limits
5. Click **Create** to generate vouchers

## Step 2: Export Vouchers from Omada Controller

1. **Navigate to Settings**
   - Log in to your TP-Link Omada Controller
   - Navigate to **Settings** > **Hotspot** > **Vouchers**

2. **Select Vouchers**
   - Select the vouchers you want to export
   - You can select all vouchers or specific ones
   - Use filters to narrow down vouchers by status, type, etc.

3. **Export as CSV**
   - Click the **Export** button
   - Choose **CSV** as the export format
   - The system will download a CSV file
   - The file name typically looks like: `VoucherList_YYYY-MM-DD-HH-MM.csv`
   - Save the CSV file to your computer

4. **CSV Format**
   - The CSV file includes:
     - Voucher codes (in the first "Code" column)
     - Created Time
     - Duration and expiration information
     - Traffic limits
     - Usage status
     - Site name and other metadata

## Step 3: Import Vouchers into OTP Manager

1. **Open OTP Manager Admin Dashboard**
   - Log in to OTP Manager with an admin account
   - Navigate to **Admin** > **OTP Management**

2. **Start Import Process**
   - Click the **Import OTPs** button in the toolbar
   - The import modal will appear

3. **Select Voucher Export Method**
   - Choose **Voucher Export** as the import type
   - This activates the vendor-specific parser

4. **Configure Import Settings**
   - **Vendor**: Select **TP-Link Omada** from the dropdown
   - The vendor list is dynamically populated from available parsers
   - After selecting a vendor, detailed export instructions will appear below
   - The file browser will automatically filter for the correct file type (.csv for Omada)

5. **Upload CSV File**
   - Click **Choose file** or drag and drop the CSV file
   - The file browser accepts only CSV files for the selected vendor
   - Select the CSV file you exported from Omada Controller
   - The file name typically looks like: `VoucherList_YYYY-MM-DD-HH-MM.csv`

6. **Import and Verify**
   - Click the **Import** button
   - OTP Manager will:
     - Parse the CSV file
     - Extract voucher codes from the first column
     - **Automatically filter out expired vouchers** (only active vouchers imported)
     - Validate code format (6-8 digit codes)
     - Skip duplicates if any
     - Import new codes to the database
   - Wait for the success notification
   - Check the summary showing how many codes were imported

   **Note**: Expired vouchers are automatically detected and excluded during import. Only valid, non-expired vouchers will be added to your OTP database.

## Step 4: Verify Imported Codes

1. **Check OTP Table**
   - The OTP Management table will refresh
   - New codes appear with "Available" status
   - Check the total count matches your expectations

2. **Test a Code**
   - Navigate to the user dashboard
   - Verify that codes are displayed correctly
   - Optionally mark a test code as used to verify functionality

## Troubleshooting

### CSV Parsing Errors

**Problem**: "Failed to parse CSV file"

**Solutions**:
- Ensure the CSV is a genuine Omada Controller export
- Check that the CSV is not corrupted
- Try re-exporting from Omada Controller
- Verify the CSV contains voucher codes (not an empty export)
- Make sure you selected CSV format (not PDF) when exporting

### No Codes Extracted

**Problem**: Import succeeds but 0 codes imported

**Solutions**:
- Open the CSV and verify it contains voucher codes in the first column
- Check if all codes already exist in the database (duplicates are skipped)
- **Check if all vouchers are expired** - expired vouchers are automatically filtered out
- Ensure the CSV format matches the expected Omada structure
- Verify codes are 6-8 digits (the parser only accepts this format)
- Try exporting a fresh batch of vouchers with valid expiration dates

### Duplicate Codes

**Problem**: Some codes not imported due to duplicates

**Solutions**:
- This is expected behavior - OTP Manager prevents duplicate codes
- Check existing OTPs in the database
- If duplicates are old/used, consider deleting them first
- Use bulk delete to clean up unused codes before importing

### Format Not Recognized

**Problem**: "Unknown vendor format"

**Solutions**:
- Double-check vendor selection (should be "TP-Link Omada")
- Ensure you're uploading a CSV file (not PDF, Excel, etc.)
- Verify the CSV has a header row with "Code" as the first column
- Verify your Omada Controller version is supported
- Check if Omada updated their export format (report an issue if so)

## Supported Omada Versions

The integration has been tested with:
- Omada Controller 5.x
- Omada Controller 4.x (most versions)

If you're using a different version and encounter issues, please report it.

## Related Documentation

- [Quick Import Guide](Quick-Import-Guide) - General import instructions
- [OTP Management](OTP-Management) - Managing imported OTPs
- [Adding Vendor Integrations](Adding-Vendor-Integrations) - Developer guide for adding more vendors

## Need Help?

- [Report an issue](https://github.com/gautamkrishnar/otpshare/issues/new?labels=bug,integration) for Omada integration problems
- [Request a feature](https://github.com/gautamkrishnar/otpshare/issues/new?labels=enhancement,integration) for integration improvements
- [Ask in Discussions](https://github.com/gautamkrishnar/otpshare/discussions) for community help
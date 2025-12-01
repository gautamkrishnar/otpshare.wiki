# TP-Link Omada Integration

OTP Manager provides native integration with TP-Link Omada Controller, allowing you to import guest portal vouchers directly from PDF exports.

## Overview

The TP-Link Omada integration automatically parses PDF voucher exports from the Omada Controller and extracts voucher codes for use in OTP Manager. This is particularly useful for managing guest WiFi access codes.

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

1. **Select Vouchers**
   - In the Voucher Manager, select the vouchers you want to export
   - You can select all vouchers or specific ones
   - Use filters to narrow down vouchers by status, type, etc.

2. **Export as PDF**
   - Click the **Export** button in the toolbar
   - The system will generate a PDF file
   - The PDF contains voucher codes in a formatted table
   - Save the PDF to your computer

3. **Example PDF Format**
   - The PDF typically includes:
     - Voucher codes (the actual codes you need)
     - Creation date and time
     - Usage status
     - Expiration information
     - Usage limits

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
   - This tells OTP Manager to use the Omada PDF parser

5. **Upload PDF File**
   - Click **Choose file** or drag and drop the PDF file
   - Select the PDF you exported from Omada Controller
   - The file name typically looks like: `vouchers_YYYY-MM-DD.pdf`

6. **Import and Verify**
   - Click the **Import** button
   - OTP Manager will:
     - Parse the PDF file
     - Extract voucher codes
     - Validate code format
     - Skip duplicates if any
     - Import new codes to the database
   - Wait for the success notification
   - Check the summary showing how many codes were imported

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

### PDF Parsing Errors

**Problem**: "Failed to parse PDF file"

**Solutions**:
- Ensure the PDF is a genuine Omada Controller export
- Check that the PDF is not corrupted
- Try re-exporting from Omada Controller
- Verify the PDF contains voucher codes (not an empty export)

### No Codes Extracted

**Problem**: Import succeeds but 0 codes imported

**Solutions**:
- Open the PDF and verify it contains voucher codes
- Check if all codes already exist in the database (duplicates are skipped)
- Ensure the PDF format matches the expected Omada structure
- Try exporting a fresh batch of vouchers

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
- Ensure you're uploading a PDF file (not CSV, Excel, etc.)
- Verify your Omada Controller version is supported
- Check if Omada updated their export format (report an issue if so)

## Supported Omada Versions

The integration has been tested with:
- Omada Controller 5.x
- Omada Controller 4.x (most versions)

If you're using a different version and encounter issues, please report it.

## Advanced Usage

### Bulk Import Strategy

For large-scale deployments:

1. **Generate vouchers in batches**
   - Create 100-500 vouchers per batch
   - Export each batch separately
   - Import in sequence

2. **Organize by purpose**
   - Use different voucher settings for different use cases
   - Example: Guest WiFi, Contractor Access, Event Access
   - Import each category separately
   - Use OTP Manager's search/filter to organize

3. **Schedule regular imports**
   - Export vouchers weekly/monthly
   - Keep a backup of export PDFs
   - Maintain a consistent import schedule

### Integration with Workflows

- **Pre-event setup**: Import guest codes before events
- **Contractor onboarding**: Generate and import temporary access codes
- **Guest WiFi**: Regular rotation of guest access codes
- **Audit compliance**: Keep PDF exports for audit trails

## Limitations

- Only PDF exports are supported (not CSV or other formats)
- Voucher metadata (expiration, usage limits) is not imported
  - Only voucher codes are extracted
  - All codes are imported with "Available" status
  - Manage expiration and usage within OTP Manager
- Requires manual export from Omada Controller
  - No direct API integration (planned for future)
  - Export and import process is manual

## Future Enhancements

Planned improvements for Omada integration:

- Direct API integration (no PDF export needed)
- Automatic synchronization of voucher status
- Import voucher metadata (expiration, limits)
- Bulk status updates from Omada
- Real-time voucher validation

## Related Documentation

- [Quick Import Guide](Quick-Import-Guide) - General import instructions
- [OTP Management](OTP-Management) - Managing imported OTPs
- [Adding Vendor Integrations](Adding-Vendor-Integrations) - Developer guide for adding more vendors

## Need Help?

- [Report an issue](https://github.com/gautamkrishnar/otpshare/issues/new?labels=bug,integration) for Omada integration problems
- [Request a feature](https://github.com/gautamkrishnar/otpshare/issues/new?labels=enhancement,integration) for integration improvements
- [Ask in Discussions](https://github.com/gautamkrishnar/otpshare/discussions) for community help
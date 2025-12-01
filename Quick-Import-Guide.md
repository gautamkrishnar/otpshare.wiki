# Quick Import Guide

This guide will help you import your first batch of OTPs into OTP Manager.

## Prerequisites

- Admin access to OTP Manager
- OTP codes to import (plain text, vendor export file, etc.)

## Import Methods

OTP Manager supports multiple import methods to accommodate different sources of one-time passwords.

### Method 1: Plain Text Import

Use this method when you have OTP codes in a text format (one code per line).

#### Step-by-Step Instructions

1. **Navigate to the Admin Dashboard**
   - Log in to OTP Manager with an admin account
   - Click on the "Admin" button in the top navigation bar

2. **Access OTP Management**
   - You'll land on the "OTP Management" tab by default
   - Or click on "OTP Management" in the left sidebar

3. **Open Import Dialog**
   - Click the "Import OTPs" button in the toolbar

4. **Select Plain Text Method**
   - In the import modal, select "Plain Text" as the import type

5. **Paste Your Codes**
   - Enter your OTP codes in the text area
   - One code per line
   - Example:
     ```
     ABC123DEF456
     GHI789JKL012
     MNO345PQR678
     ```

6. **Import**
   - Click "Import" button
   - Wait for the success confirmation
   - Your OTPs are now available!

### Method 2: Vendor Export Import

Use this method when you have OTP codes exported from network equipment (TP-Link Omada, etc.).

#### Step-by-Step Instructions

1. **Navigate to the Admin Dashboard**
   - Log in to OTP Manager with an admin account
   - Click on the "Admin" button in the top navigation bar

2. **Access OTP Management**
   - You'll land on the "OTP Management" tab by default
   - Or click on "OTP Management" in the left sidebar

3. **Open Import Dialog**
   - Click the "Import OTPs" button in the toolbar

4. **Select Voucher Export Method**
   - In the import modal, select "Voucher Export" as the import type

5. **Choose Your Vendor**
   - Select your network equipment vendor from the dropdown
   - Currently supported: TP-Link Omada
   - More vendors coming soon!

6. **Upload Export File**
   - Click "Choose file" or drag and drop your export file
   - For TP-Link Omada: Upload the PDF file exported from Omada Controller
   - See [TP-Link Omada Integration](TP‐Link-Omada-Integration) for detailed instructions

7. **Import**
   - Click "Import" button
   - The system will parse the file and extract OTP codes
   - Wait for the success confirmation
   - Your OTPs are now available!

## Verification

After importing, verify your OTPs:

1. Check the "Available" count in the OTP table
2. Browse the OTP list to ensure codes were imported correctly
3. Test by accessing the user dashboard and checking if OTPs are displayed

## Tips & Best Practices

### Bulk Imports
- You can import thousands of OTPs at once
- The system handles large imports efficiently
- Consider importing in batches if you have performance concerns

### Code Format
- OTP codes are case-sensitive
- Codes can contain letters, numbers, and some special characters
- Whitespace is automatically trimmed
- Duplicate codes are detected and skipped

### Error Handling
- If an import fails, check the error message for details
- Common issues:
  - Invalid file format
  - Duplicate codes
  - Malformed code format
  - File parsing errors

### After Import
- Imported OTPs are immediately available to users
- Status is set to "Available" by default
- You can bulk delete or mark as used if needed

## Next Steps

- [Manage imported OTPs](OTP-Management)
- [Set up vendor integrations](TP‐Link-Omada-Integration)
- [Configure user access](User-Management)

## Need Help?

- Check vendor-specific guides for detailed integration instructions
- [Report an issue](https://github.com/gautamkrishnar/otpshare/issues/new?labels=bug) if you encounter problems
- [Ask in Discussions](https://github.com/gautamkrishnar/otpshare/discussions) for community help
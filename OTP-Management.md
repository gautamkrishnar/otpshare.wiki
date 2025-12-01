# OTP Management

Guide for managing OTPs in the admin dashboard.

## Overview

The OTP Management tab provides tools for importing, viewing, searching, and managing one-time passwords. This is the primary interface for administrators to handle OTP operations.

## Accessing OTP Management

1. Log in with an admin account
2. Click **Admin** button in the top navigation
3. Select **OTP Management** from the sidebar (default tab)

## OTP Table

The main table displays all OTPs in the system.

### Table Columns

| Column | Description |
|--------|-------------|
| **Code** | The actual OTP code |
| **Status** | Current status (Available, Used) |
| **Imported By** | Username who imported this OTP |
| **Imported At** | Date and time of import |
| **Used By** | Username who marked as used (if applicable) |
| **Used At** | Date and time marked as used (if applicable) |

### Status Indicators

- **Available** 🟢 - Ready to be used
- **Used** 🔴 - Already consumed

### Bulk Selection

- Click checkboxes to select individual OTPs
- Click header checkbox to select all on current page
- Use **Shift+Click** to select a range

## Importing OTPs

### Quick Import

1. Click **Import OTPs** button in toolbar
2. Choose import method:
   - **Voucher Export** - For vendor files (PDF, CSV)
   - **Plain Text** - For text input or files
3. Follow on-screen instructions
4. Click **Import**

See [Quick Import Guide](Quick-Import-Guide) for detailed instructions.

### Import Methods

#### Voucher Export

For network equipment vendors:

1. Select **Voucher Export**
2. Choose vendor from dropdown:
   - TP-Link Omada
   - UniFi Network (coming soon)
   - Cisco Meraki (coming soon)
3. Upload vendor export file
4. Click **Import**

**Supported Formats**:
- TP-Link Omada: PDF exports
- More vendors: Coming soon

#### Plain Text

For manual entry or text files:

1. Select **Plain Text**
2. Paste codes in text area (one per line)
3. Or upload a .txt file
4. Click **Import**

**Format Requirements**:
- One code per line
- No blank lines
- Whitespace is automatically trimmed
- Duplicate codes are skipped

### Import Results

After import, you'll see:
- **Success Count**: Number of codes imported
- **Skipped**: Duplicate codes not imported
- **Failed**: Codes that failed validation

Example:
```
✓ Successfully imported 45 OTPs
⚠ Skipped 3 duplicate codes
✗ Failed to import 2 invalid codes
```

## Searching and Filtering

### Search by Code

1. Enter code in search box
2. Press Enter or click search icon
3. Table filters to matching codes

**Search Features**:
- Case-insensitive
- Partial matching
- Instant results

### Filter by Status

Use the status dropdown to filter:
- **All** - Show all OTPs
- **Available** - Show only available OTPs
- **Used** - Show only used OTPs

### Combined Filters

Combine search and status filter:
1. Select status filter
2. Enter search term
3. Both filters apply simultaneously

## OTP Actions

### Mark as Used (Single)

For individual OTPs:

1. Locate the OTP in table
2. Click **Actions** menu (⋮)
3. Select **Mark as Used**
4. Confirm the action
5. Status updates to "Used"

**Note**: This is typically done by end-users from the dashboard. Admins can manually mark codes as used if needed.

### Mark as Used (Bulk)

For multiple OTPs:

1. Select OTPs using checkboxes
2. Click **Mark as Used** in toolbar
3. Confirm the action
4. Selected OTPs marked as used

**Use Cases**:
- Expired codes
- Codes distributed offline
- Clean up unused codes

### Delete OTP (Single)

1. Locate the OTP in table
2. Click **Actions** menu (⋮)
3. Select **Delete**
4. Confirm deletion
5. OTP removed from database

**Warning**: Deletion is permanent and cannot be undone.

### Delete OTPs (Bulk)

1. Select OTPs using checkboxes
2. Click **Delete** in toolbar
3. Confirm deletion
4. Selected OTPs removed

**Use Cases**:
- Remove test codes
- Clean up expired codes
- Remove codes from wrong batch

## OTP Statistics

View quick statistics at the top:

- **Total OTPs**: All OTPs in system
- **Available**: Unused OTPs ready for distribution
- **Used**: Consumed OTPs
- **Usage Rate**: Percentage of used OTPs

Example:
```
Total: 1,000  |  Available: 750  |  Used: 250  |  Usage: 25%
```

## Pagination

Navigate large datasets:

- **Items per page**: Choose 10, 25, 50, or 100
- **Page navigation**: First, Previous, Next, Last
- **Jump to page**: Enter page number directly

## Sorting

Click column headers to sort:

- **Code**: Alphabetical order
- **Status**: Available first, then Used
- **Imported At**: Most recent first
- **Used At**: Most recent first

Click again to reverse sort order.

## Best Practices

### Organizing OTPs

1. **Import in batches**
   - Separate by purpose (guest WiFi, contractors, events)
   - Use consistent timing (weekly, monthly)
   - Keep records of import dates

2. **Regular cleanup**
   - Review unused codes periodically
   - Delete test imports
   - Archive used codes (future feature)

3. **Monitor usage**
   - Track usage rates
   - Identify patterns
   - Plan ahead for refills

### Security

1. **Access control**
   - Only grant admin access to trusted users
   - Regular password changes
   - Monitor import logs

2. **Code protection**
   - Don't share codes publicly
   - Use HTTPS in production
   - Secure export files

### Performance

1. **Large imports**
   - Import in batches of 1,000-5,000
   - Schedule during off-peak hours
   - Monitor system resources

2. **Database maintenance**
   - Regular backups
   - Vacuum/optimize database
   - Archive old data

## Troubleshooting

### Import Fails

**Problem**: Import button does nothing or shows error

**Solutions**:
- Check file format matches vendor
- Verify file isn't corrupted
- Ensure file size is under limit (10MB default)
- Check browser console for errors

### Duplicate Codes

**Problem**: "Skipped N duplicate codes" message

**Solutions**:
- This is normal - duplicates are automatically skipped
- Check if codes already exist in database
- Review import source for duplicates

### Search Not Working

**Problem**: Search returns no results

**Solutions**:
- Check spelling and formatting
- Try partial search
- Clear filters and try again
- Refresh the page

### Bulk Actions Fail

**Problem**: Bulk delete or mark as used fails

**Solutions**:
- Check that codes are selected
- Verify you have admin permissions
- Try smaller batches
- Check server logs for errors

## Keyboard Shortcuts

- `Ctrl/Cmd + F` - Focus search box
- `Shift + Click` - Select range
- `Ctrl/Cmd + A` - Select all (in table)
- `Esc` - Clear selection/close modal

## Related Documentation

- [Quick Import Guide](Quick-Import-Guide) - Import instructions
- [TP-Link Omada Integration](TP‐Link-Omada-Integration) - Vendor integration
- [User Management](User-Management) - Managing users

## Need Help?

- [GitHub Issues](https://github.com/gautamkrishnar/otpshare/issues)
- [GitHub Discussions](https://github.com/gautamkrishnar/otpshare/discussions)
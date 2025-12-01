# Dashboard Usage

Guide for end-users accessing and using OTPs from the dashboard.

## Overview

The Dashboard is the main interface for regular users to access and consume available OTP codes. It provides a simple, clean interface focused on retrieving one code at a time.

## Accessing the Dashboard

### Login

1. Navigate to OTP Manager URL
2. Enter your username and password
3. Click **Login**
4. You'll be redirected to the dashboard

### First-Time Login

If this is your first login:

1. Use credentials provided by your administrator
2. **Recommended**: Change your password immediately
   - Click user menu (top right)
   - Select **Change Password**
   - Enter current and new password

## Dashboard Interface

### Main Display

The dashboard shows:

1. **OTP Code** - Large, prominent display of current code
2. **Counter** - Number of available codes remaining
3. **Copy Button** - Quick copy to clipboard
4. **Mark as Used Button** - Consume the current code
5. **Info Text** - Helpful instructions

### Code Display

The OTP code is displayed in a large, easy-to-read format:

```
┌─────────────────────────┐
│                         │
│   ABCD-1234-EFGH-5678   │
│                         │
└─────────────────────────┘
```

**Features**:
- Large, monospace font
- High contrast for readability
- Click to copy
- No scrolling needed

### Available Count

At the top of the card:

```
🟢 750 codes available
```

Shows how many unused OTPs are in the system.

## Using OTPs

### Copying a Code

**Method 1: Copy Button**
1. Click **Copy Code** button
2. Code copied to clipboard
3. Button shows "Copied!" confirmation

**Method 2: Click Code**
1. Click directly on the code display
2. Code copied to clipboard
3. Visual feedback shown

**Paste the Code**:
- Paste into your WiFi login
- Use in guest portal
- Enter into access system
- Share with recipient

### Marking as Used

After you've used the code:

1. Click **Mark as Used** button
2. Code is marked as consumed
3. Next available code appears automatically
4. Counter decrements by 1

**Important**: Only mark as used after you've successfully used the code. This action cannot be undone.

### One Code at a Time

The system shows **one code at a time** by design:

- Prevents users from hoarding codes
- Ensures fair distribution
- Reduces waste
- Simplifies interface

To get another code, mark the current one as used.

## Dashboard Features

### Auto-Refresh

Dashboard automatically refreshes when:
- You mark a code as used
- Codes are imported by admin
- Another user consumes the last available code

No page reload needed - updates happen in real-time.

### No Codes Available

If no codes are available, you'll see:

```
┌─────────────────────────────────┐
│   No OTPs Available             │
│                                 │
│   There are no unused OTPs      │
│   available at the moment.      │
│                                 │
│   Please contact an             │
│   administrator to import       │
│   new codes.                    │
└─────────────────────────────────┘
```

**What to do**:
- Wait for admin to import more codes
- Contact your administrator
- Check back later

### Admin Access

If you're an admin, you'll see:
- **Admin Button** - Quick access to admin dashboard
- Can switch between dashboard and admin view
- Regular users don't see this button

## User Menu

Click your username (top right) to access:

### Change Password

1. Click user menu
2. Select **Change Password**
3. Fill in form:
   - Current password
   - New password (min 8 characters)
   - Confirm new password
4. Click **Change Password**

**Tips**:
- Use a strong, unique password
- Mix letters, numbers, symbols
- Don't reuse passwords
- Store securely

### Logout

1. Click user menu
2. Select **Logout**
3. Redirected to login page

**Note**: Always logout on shared computers.

## Common Workflows

### Single User Workflow

1. **Login** to dashboard
2. **View** the available code
3. **Copy** the code
4. **Use** the code (WiFi, guest access, etc.)
5. **Mark as Used** when successful
6. **Repeat** as needed

### Sharing Codes Workflow

If you need to provide codes to others:

1. **Copy** the current code
2. **Share** with recipient (email, message, verbally)
3. **Wait** for confirmation they've used it
4. **Mark as Used** after confirmation
5. **Repeat** for next recipient

**Best Practice**: Don't share multiple codes at once. Share one, wait for confirmation, then share the next.

### Event/Batch Workflow

For events requiring multiple codes:

1. **Coordinate** with admin for sufficient codes
2. **Document** codes as you distribute them
3. **Mark as Used** in batches after event
4. **Report** usage to admin

**Note**: For large events, consider admin access or custom workflow.

## Tips & Best Practices

### Using Codes Effectively

1. **Copy before using**
   - Don't rely on memory
   - Copy to clipboard first
   - Paste directly into login

2. **Verify before marking used**
   - Ensure code worked
   - Confirm successful login/access
   - Double-check before clicking "Mark as Used"

3. **Don't hoard codes**
   - Only copy what you need immediately
   - Mark as used promptly
   - Don't screenshot/save multiple codes

### Security

1. **Protect your account**
   - Use strong password
   - Don't share credentials
   - Logout when done
   - Change password regularly

2. **Handle codes securely**
   - Don't post codes publicly
   - Share only with intended recipients
   - Delete copied codes after use
   - Don't email to large groups

3. **Report issues**
   - Suspicious activity
   - Codes not working
   - Account problems
   - System errors

### Performance

1. **Browser compatibility**
   - Use modern browser (Chrome, Firefox, Safari, Edge)
   - Enable JavaScript
   - Allow clipboard access
   - Clear cache if issues

2. **Network**
   - Stable internet connection
   - HTTPS enabled (check URL)
   - No VPN conflicts

## Troubleshooting

### Cannot Login

**Problem**: Invalid username or password

**Solution**:
- Check username spelling (case-sensitive)
- Verify password is correct
- Contact admin for password reset
- Clear browser cache and try again

---

**Problem**: Account locked or disabled

**Solution**:
- Contact administrator
- Account may have been deleted
- May need to be recreated

### No Codes Displayed

**Problem**: "No OTPs Available" message

**Solution**:
- Wait for admin to import codes
- Contact administrator
- Check back later
- Verify you're logged in correctly

---

**Problem**: Dashboard is blank/empty

**Solution**:
- Refresh the page (F5)
- Clear browser cache
- Try different browser
- Check browser console for errors

### Copy Not Working

**Problem**: Code doesn't copy to clipboard

**Solution**:
- Grant clipboard permission to browser
- Try clicking the code directly
- Manually select and copy (Ctrl/Cmd+C)
- Check browser compatibility

---

**Problem**: "Copied!" doesn't appear

**Solution**:
- Code may still be copied (try pasting)
- Refresh the page
- Try copy button instead of clicking code

### Mark as Used Fails

**Problem**: Button doesn't respond or shows error

**Solution**:
- Check internet connection
- Refresh the page
- Try again
- Contact administrator if persists

---

**Problem**: Code doesn't change after marking used

**Solution**:
- May be the last available code
- Refresh the page
- Check counter for available codes
- Contact admin for more codes

### Code Already Used

**Problem**: Code marked as used but didn't work

**Solution**:
- **If you haven't used it yet**: Contact admin
- **If marked by mistake**: Cannot undo - get next code
- **If code expired**: Check with code provider
- **If code invalid**: Report to administrator

### Interface Issues

**Problem**: Buttons overlap or text cut off

**Solution**:
- Zoom out browser (Ctrl/Cmd + -)
- Use larger screen resolution
- Try mobile/desktop view toggle
- Clear browser cache

---

**Problem**: Dark/light mode issue

**Solution**:
- Toggle theme button (top right)
- Check system theme settings
- Clear browser cache

## Keyboard Shortcuts

- `Ctrl/Cmd + C` - Copy code (when clicked)
- `Enter` - Mark as used (when focused)
- `Esc` - Close modal (if any)

## Mobile Usage

### Mobile Interface

The dashboard is fully responsive:
- Large buttons for touch
- Readable code display
- Optimized layout
- Full functionality

### Mobile Tips

1. **Copy to clipboard**
   - Tap code or copy button
   - Works on iOS and Android

2. **Screen rotation**
   - Works in portrait or landscape
   - Auto-adjusts layout

3. **Browser choice**
   - Safari (iOS)
   - Chrome (Android)
   - Firefox (both)

## Related Documentation

- [OTP Management](OTP-Management) - Admin guide
- [User Management](User-Management) - Account management
- [Quick Import Guide](Quick-Import-Guide) - For admins

## Getting Help

- Contact your system administrator
- [Report Issue](https://github.com/gautamkrishnar/otpshare/issues) (technical problems)
- [Ask Question](https://github.com/gautamkrishnar/otpshare/discussions) (general help)

## Frequently Asked Questions

**Q: How many codes can I get at once?**
A: One at a time. Mark as used to get the next code.

**Q: Can I see previously used codes?**
A: No, only the current available code is shown.

**Q: What if I accidentally mark as used?**
A: Cannot be undone. Move on to the next code.

**Q: How do I request more codes?**
A: Contact your administrator to import more.

**Q: Can I choose which code to use?**
A: No, codes are distributed sequentially/randomly.

**Q: Is there a mobile app?**
A: No, use the web interface on mobile browser.

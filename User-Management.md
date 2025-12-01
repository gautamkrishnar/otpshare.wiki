# User Management

Guide for managing users and roles in OTP Manager.

## Overview

User Management allows administrators to create, modify, and delete user accounts. OTP Manager supports two user roles: regular users and administrators.

## User Roles

### Regular User

**Permissions**:
- View available OTPs on dashboard
- Copy OTP codes
- Mark OTPs as used
- Change own password

**Cannot**:
- Access admin dashboard
- Import OTPs
- Manage users
- Delete OTPs
- View all OTPs

### Administrator

**Permissions**:
- All regular user permissions
- Access admin dashboard
- Import and manage OTPs
- Create/edit/delete users
- View system settings
- Bulk operations

## Accessing User Management

1. Log in with an admin account
2. Click **Admin** button in the top navigation
3. Select **User Management** from the sidebar

## User Table

The main table displays all users in the system.

### Table Columns

| Column | Description |
|--------|-------------|
| **Username** | Unique username for login |
| **Role** | User or Admin |
| **Created At** | Account creation date |
| **Actions** | Edit, Delete buttons |

### Role Badges

- **Admin** 🔵 - Administrator account
- **User** 🟢 - Regular user account

## Creating Users

### Create New User

1. Click **Add User** button in toolbar
2. Fill in user details:
   - **Username**: Unique identifier (alphanumeric, underscore, hyphen)
   - **Password**: Minimum 8 characters
   - **Role**: Select User or Admin
3. Click **Create User**
4. New user appears in table

### Username Requirements

- Length: 3-50 characters
- Characters: Letters (a-z, A-Z), numbers (0-9), underscore (_), hyphen (-)
- Must be unique
- Case-sensitive

**Valid Examples**:
- `john_doe`
- `admin-2024`
- `user123`

**Invalid Examples**:
- `ab` (too short)
- `user@domain` (invalid characters)
- `john doe` (spaces not allowed)

### Password Requirements

- Minimum 8 characters
- Recommended: Mix of uppercase, lowercase, numbers, symbols
- No maximum length
- Changed on first login (recommended)

### Best Practices for User Creation

1. **Username conventions**
   - Use consistent naming scheme
   - Include department or role: `wifi_admin`, `guest_manager`
   - Document naming convention

2. **Initial passwords**
   - Generate random passwords
   - Use password generator: `openssl rand -base64 12`
   - Require password change on first login
   - Communicate securely (not via email)

3. **Role assignment**
   - Grant minimum necessary permissions
   - Regular users for most staff
   - Admin only for trusted personnel
   - Review roles periodically

## Editing Users

### Edit User Details

1. Locate user in table
2. Click **Edit** button in Actions column
3. Modify:
   - Username (if not in use elsewhere)
   - Role (User ↔ Admin)
4. Click **Save Changes**

**Note**: Cannot change password here - users must use "Change Password" feature.

### Promoting to Admin

1. Click **Edit** on user
2. Change role to **Admin**
3. Click **Save Changes**
4. User now has admin permissions

**Warning**: Only promote trusted users. Admins have full system access.

### Demoting from Admin

1. Click **Edit** on admin user
2. Change role to **User**
3. Click **Save Changes**
4. User loses admin permissions immediately

**Warning**: Cannot demote yourself. Another admin must perform this action.

## Deleting Users

### Delete Single User

1. Locate user in table
2. Click **Delete** button in Actions column
3. Confirm deletion
4. User account removed

**Warning**: Deletion is permanent. User's historical data (import logs, usage logs) is preserved.

### Cannot Delete

You **cannot** delete:
- Your own account (prevents lockout)
- The last admin account (prevents total lockout)

To delete these users:
- Create another admin first
- Log in as the other admin
- Delete the original account

### What Happens on Deletion

- User account removed from database
- Cannot log in anymore
- Historical data preserved:
  - OTP import records
  - Usage logs
  - Audit trail
- Associated records show deleted user ID

## Password Management

### Change Own Password

All users can change their password:

1. Click user menu (top right)
2. Select **Change Password**
3. Enter:
   - Current password
   - New password
   - Confirm new password
4. Click **Change Password**

### Reset User Password (Admin)

Admins **cannot** directly reset passwords for security. Options:

**Option 1: Delete and Recreate**
1. Delete the user
2. Create new user with same username
3. Set new password
4. Communicate to user

**Option 2: Direct Database** (Advanced)
```sql
-- Generate bcrypt hash for 'newpassword'
-- Use an online bcrypt generator or Node.js:
-- node -e "console.log(require('bcrypt').hashSync('newpassword', 10))"

UPDATE users
SET password_hash = '$2b$10$...'
WHERE username = 'username';
```

**Note**: Password reset feature is planned for future release.

## Searching Users

### Search by Username

1. Enter username in search box
2. Press Enter or click search icon
3. Table filters to matching users

**Search Features**:
- Case-insensitive
- Partial matching
- Instant results

### Filter by Role

Use the role dropdown to filter:
- **All** - Show all users
- **Admin** - Show only administrators
- **User** - Show only regular users

## User Statistics

View quick statistics at the top:

- **Total Users**: All user accounts
- **Admins**: Number of administrators
- **Regular Users**: Number of regular users

Example:
```
Total: 25  |  Admins: 3  |  Users: 22
```

## Security Best Practices

### Account Security

1. **Strong passwords**
   - Require minimum 8 characters
   - Recommend 12+ characters
   - Mix of character types
   - No common words/patterns

2. **Admin accounts**
   - Limit number of admins
   - Review admin list quarterly
   - Remove admin access when not needed
   - Use personal accounts (not shared)

3. **Regular users**
   - Create individual accounts
   - No shared credentials
   - Unique usernames
   - Regular access review

### Access Control

1. **Principle of least privilege**
   - Regular users by default
   - Admin only when necessary
   - Temporary admin access for specific tasks

2. **Periodic review**
   - Monthly user audit
   - Remove inactive accounts
   - Verify role assignments
   - Check for anomalies

3. **Onboarding/Offboarding**
   - Create accounts before first day
   - Delete accounts immediately on termination
   - Document access procedures
   - Regular training

### Password Policies

Recommended policies:

1. **Creation**
   - Minimum 8 characters (enforce)
   - Complexity requirements (recommend)
   - No reuse of recent passwords (future)
   - Expiration period (future)

2. **Changes**
   - Change on first login
   - Change every 90 days (recommend)
   - Immediate change if compromised
   - Secure communication of initial password

3. **Storage**
   - Never store plain text
   - bcrypt hashing (built-in)
   - Secure transmission (HTTPS)

## Bulk Operations

### Import Users (Future)

Planned feature for bulk user creation from CSV:

```csv
username,role,password
john_doe,user,temporarypass123
jane_admin,admin,adminpass456
```

### Export Users (Future)

Export user list for audit/backup purposes.

## Troubleshooting

### Cannot Create User

**Problem**: "Username already exists"

**Solution**: Choose a different username

---

**Problem**: "Invalid username format"

**Solution**: Use only letters, numbers, underscore, hyphen (3-50 chars)

---

**Problem**: "Password too short"

**Solution**: Use at least 8 characters

### Cannot Delete User

**Problem**: Cannot delete own account

**Solution**: Another admin must delete your account

---

**Problem**: Cannot delete last admin

**Solution**: Create another admin first, then delete

### Cannot Edit User

**Problem**: Edit button greyed out

**Solution**:
- Ensure you're logged in as admin
- Refresh the page
- Check for system errors

### Login Issues After Edit

**Problem**: User cannot log in after username change

**Solution**: User must use new username to log in

## Related Documentation

- [OTP Management](OTP-Management) - Managing OTPs
- [Dashboard Usage](Dashboard-Usage) - End-user dashboard
- [Installation Guide](Installation-Guide) - First admin account setup

## Need Help?

- [GitHub Issues](https://github.com/gautamkrishnar/otpshare/issues)
- [GitHub Discussions](https://github.com/gautamkrishnar/otpshare/discussions)

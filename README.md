# OTP Manager Wiki - Documentation Files

This directory contains all the documentation pages for the OTP Manager wiki. These files are ready to be uploaded to the GitHub wiki.

## Wiki Pages Created

### Main Pages

1. **Home.md** - Wiki landing page with navigation to all guides
2. **Quick-Import-Guide.md** - Step-by-step guide for importing OTPs
3. **Installation-Guide.md** - Complete installation and deployment guide

### User Guides

4. **Dashboard-Usage.md** - End-user dashboard guide
5. **OTP-Management.md** - Admin guide for managing OTPs
6. **User-Management.md** - Admin guide for managing users

### Integration Guides

7. **TP‐Link-Omada-Integration.md** - Detailed TP-Link Omada integration guide

### Developer Documentation

8. **Development-Setup.md** - Local development environment setup
9. **Architecture-Overview.md** - System architecture and design
10. **Contributing.md** - Contribution guidelines
11. **Adding-Vendor-Integrations.md** - Guide for adding new vendor parsers

## How to Upload to GitHub Wiki

### Method 1: Using GitHub Web Interface

1. Navigate to your repository's wiki: `https://github.com/gautamkrishnar/otpshare/wiki`
2. Click "New Page" for each document
3. Set the page title (use the filename without .md extension)
4. Copy the content from each .md file
5. Click "Save Page"

### Method 2: Using Git Clone

1. Clone the wiki repository:
   ```bash
   git clone https://github.com/gautamkrishnar/otpshare.wiki.git
   ```

2. Copy all wiki files:
   ```bash
   cp wiki/*.md otpshare.wiki/
   ```

3. Commit and push:
   ```bash
   cd otpshare.wiki
   git add .
   git commit -m "Add comprehensive wiki documentation"
   git push origin master
   ```

### Method 3: Using This Directory Directly

1. Navigate to the wiki directory in this repository:
   ```bash
   cd wiki/
   ```

2. Initialize as git repository (if not already):
   ```bash
   git init
   ```

3. Add wiki remote:
   ```bash
   git remote add origin https://github.com/gautamkrishnar/otpshare.wiki.git
   ```

4. Push to wiki:
   ```bash
   git add .
   git commit -m "Add comprehensive wiki documentation"
   git push -f origin master
   ```

## Page Organization

### Navigation Structure

```
Home
├── Getting Started
│   ├── Installation Guide
│   ├── Quick Import Guide
│   └── Dashboard Usage
│
├── Integrations
│   ├── TP-Link Omada Integration
│   └── [Future vendor guides]
│
├── User Guides
│   ├── OTP Management
│   └── User Management
│
└── Developer Documentation
    ├── Development Setup
    ├── Architecture Overview
    ├── Contributing Guide
    └── Adding Vendor Integrations
```

## Updating Documentation

When updating the wiki:

1. Edit the corresponding .md file in this directory
2. Test locally if possible (using a Markdown viewer)
3. Commit changes to the wiki repository
4. Update the main README.md if links change

## Maintenance Checklist

- [ ] Keep screenshots up to date
- [ ] Update version-specific information
- [ ] Verify all internal links work
- [ ] Add new vendor integrations as they're added
- [ ] Review and update quarterly
- [ ] Fix reported issues/typos
- [ ] Keep examples current

## Documentation Standards

### Writing Style

- Use clear, concise language
- Write in second person ("you")
- Use active voice
- Include examples
- Provide context before details

### Formatting

- Use proper Markdown syntax
- Include code blocks with language tags
- Use tables for comparisons
- Add screenshots where helpful
- Use consistent heading levels

### Code Examples

- Provide complete, working examples
- Include comments for clarity
- Use realistic data
- Show both input and output
- Highlight important parts

## Wiki Statistics

- **Total Pages**: 11
- **User Guides**: 3
- **Developer Guides**: 4
- **Integration Guides**: 1
- **Setup Guides**: 2
- **Main Pages**: 1

## Contributing to Documentation

See [Contributing.md](Contributing.md) for guidelines on:
- Writing documentation
- Code examples
- Screenshots
- Style guide
- Review process

## Links Reference

All wiki pages use relative links for easy navigation:

- `[Quick Import Guide](Quick-Import-Guide)`
- `[Development Setup](Development-Setup)`
- `[Architecture Overview](Architecture-Overview)`

## Future Documentation

Planned additions:

- [ ] API Reference
- [ ] Environment Configuration
- [ ] Deployment Best Practices
- [ ] Backup and Recovery
- [ ] Troubleshooting Guide
- [ ] FAQ
- [ ] Video Tutorials
- [ ] Migration Guides
- [ ] Performance Tuning
- [ ] Security Best Practices

## Feedback

Found an issue with the documentation?

- [Report Documentation Issue](https://github.com/gautamkrishnar/otpshare/issues/new?labels=documentation)
- [Suggest Improvement](https://github.com/gautamkrishnar/otpshare/discussions)

## License

Documentation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

# Plugin Submission Guide

## Requirements

- ✅ Single `.py` file (or ZIP for multi-file plugins)
- ✅ Inherits from `BasePlugin` or `BaseConverter`
- ✅ Contains complete metadata docstring
- ✅ Passes validation

## Metadata Format

```python
"""
Universal Manga Downloader Plugin

Name: Your Plugin Name
Author: Your Name
Version: 1.0.0
Description: Brief description of what your plugin does
Repository: https://github.com/yourname/your-repo
License: MIT
Dependencies: requests>=2.28.0, pillow>=10.0.0
"""
```

## Submission Steps

1. **Fork the repository**
   ```bash
   gh repo fork yourusername/universal-manga-downloader
   ```

2. **Add your plugin**
   ```bash
   # For parsers
   cp your_parser.py community-plugins/parsers/

   # For converters
   cp your_converter.py community-plugins/converters/
   ```

3. **Validate**
   ```bash
   python scripts/validate_community_plugin.py community-plugins/parsers/your_parser.py
   ```

4. **Create Pull Request**
   - Title: `[Plugin] Add YourPluginName`
   - Description: Explain what sites/formats your plugin supports
   - Include screenshots if applicable

5. **Wait for Review**
   - Maintainers will review your code for security
   - Once approved, it will be merged and appear in the wiki

## Review Checklist

- [ ] Plugin validates successfully
- [ ] No malicious code (exec, eval, os.system, etc.)
- [ ] Follows naming conventions
- [ ] Has complete metadata
- [ ] Works as described

---

Need help? [Open an issue](https://github.com/yourusername/universal-manga-downloader/issues)
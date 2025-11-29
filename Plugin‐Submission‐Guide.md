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
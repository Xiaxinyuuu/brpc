# Code Formatting Guide

This document describes the code formatting tools and conventions used in the brpc project.

## Overview

To ensure consistent code style across the project, we provide configuration files for automatic code formatting:

- `.clang-format`: Configuration for clang-format tool
- `.editorconfig`: Configuration for editors and IDEs

## Tools

### clang-format

[clang-format](https://clang.llvm.org/docs/ClangFormat.html) is a tool to automatically format C++ code according to a set of rules and heuristics.

#### Installation

**Ubuntu/Debian:**
```bash
sudo apt-get install clang-format
```

**macOS:**
```bash
brew install clang-format
```

**Windows:**
Download from [LLVM releases](https://releases.llvm.org/) or install via package manager.

#### Usage

Format a single file:
```bash
clang-format -i src/brpc/server.cpp
```

Format all source files:
```bash
find src -name "*.cpp" -o -name "*.h" | xargs clang-format -i
```

Check formatting without modifying files:
```bash
clang-format --dry-run --Werror src/brpc/server.cpp
```

### EditorConfig

[EditorConfig](https://editorconfig.org/) helps maintain consistent coding styles between different editors and IDEs.

Most modern editors support EditorConfig automatically. If your editor doesn't support it natively, you may need to install a plugin.

#### Supported Editors

- Visual Studio Code (built-in)
- IntelliJ IDEA / CLion (built-in)
- Vim (plugin required)
- Emacs (plugin required)
- Sublime Text (plugin required)

## IDE Integration

### Visual Studio Code

1. Install the "C/C++" extension by Microsoft
2. The `.clang-format` file will be automatically detected
3. Format on save can be enabled in settings:
   ```json
   {
     "editor.formatOnSave": true,
     "C_Cpp.clang_format_style": "file"
   }
   ```

### CLion

1. Go to Settings → Editor → Code Style → C/C++
2. Click "Set from..." → "clang-format"
3. Select the `.clang-format` file in the project root
4. Enable "Format code on save" if desired

### Vim

Add to your `.vimrc`:
```vim
" Auto-format with clang-format
map <C-K> :py3f /usr/share/clang/clang-format.py<cr>
imap <C-K> <c-o>:py3f /usr/share/clang/clang-format.py<cr>
```

## Code Style Rules

Our `.clang-format` configuration is based on Google C++ Style Guide with the following key settings:

- **Indentation**: 4 spaces (no tabs)
- **Line length**: 100 characters maximum
- **Braces**: Allman style (opening brace on new line)
- **Includes**: Preserve existing order (don't auto-sort)
- **Alignment**: Align trailing comments and function parameters

## CI Integration

The project includes a GitHub Actions workflow (`code-format-check.yml`) that automatically checks code formatting on pull requests. If formatting issues are detected, the CI will fail and provide instructions on how to fix them.

## Best Practices

1. **Format before committing**: Always run clang-format on your changes before creating a pull request
2. **Use editor integration**: Configure your editor to format code automatically
3. **Consistent style**: Follow the existing code style in the file you're editing
4. **Small changes**: When reformatting existing code, do it in separate commits from functional changes

## Troubleshooting

### clang-format not found
Make sure clang-format is installed and available in your PATH:
```bash
which clang-format
clang-format --version
```

### Different formatting results
Ensure you're using a compatible version of clang-format (version 10 or later recommended).

### Editor not respecting .clang-format
1. Check if your editor supports clang-format
2. Verify the `.clang-format` file is in the project root
3. Check editor-specific configuration for clang-format integration

## Contributing

If you find issues with the formatting configuration or have suggestions for improvements, please:

1. Create an issue describing the problem
2. Provide examples of the current vs. expected formatting
3. Test your changes with various code samples before submitting a PR
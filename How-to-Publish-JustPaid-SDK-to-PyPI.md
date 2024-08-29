# How to Publish Updates to Your Python SDK on PyPI

This guide outlines the steps to publish updates to an existing Python SDK on PyPI (Python Package Index). Ensure you have the necessary permissions and credentials before proceeding.

## Prerequisites

- Python installed on your system
- `setuptools`, `wheel`, and `twine` packages installed
- Access to the SDK's source code repository
- PyPI account with permissions to update the package

## Step-by-Step Guide

### 1. Update Your SDK

- Make necessary changes to your SDK code.
- Update the version number in `setup.py` or `__init__.py` (depending on your package structure).
- Update CHANGELOG.md or README.md with release notes if applicable.

### 2. Create a New Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

### 3. Install Required Packages

```bash
pip install setuptools wheel twine
```

### 4. Build the Distribution Packages

Navigate to the root directory of your SDK and run:

```bash
python setup.py sdist bdist_wheel
```

This command creates both source and wheel distributions in the `dist/` directory.

### 5. Check the Distribution (Optional but Recommended)

Use `twine` to check if your package description will render correctly on PyPI:

```bash
twine check dist/*
```

Address any warnings or errors before proceeding.

### 6. Upload to TestPyPI (Optional but Recommended)

Test your package on TestPyPI before publishing to the main PyPI:

```bash
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

### 7. Test the Uploaded Package

Install your package from TestPyPI in a new virtual environment:

```bash
pip install --index-url https://test.pypi.org/simple/ --no-deps your-package-name
```

Verify that the package installs and functions correctly.

### 8. Upload to PyPI

Once you're confident everything is working, upload to the main PyPI:

```bash
twine upload dist/*
```

You'll be prompted for your PyPI username and password or API token 

### 9. Verify the Upload

Check your package page on PyPI to ensure the new version is listed and the description renders correctly.

### 10. Tag the Release in Your Version Control System

Create a new tag in your Git repository:

```bash
git tag -a v1.2.3 -m "Release version 1.2.3"
git push origin v1.2.3
```

Replace `1.2.3` with your actual version number.

## Best Practices

- Always increment the version number for each new release.
- Use semantic versioning (MAJOR.MINOR.PATCH).
- Keep your PyPI credentials secure and don't share them.
- Use long descriptions in your `setup.py` to provide detailed information about your package on PyPI.
- Maintain a CHANGELOG.md file to track changes between versions.

## Troubleshooting

- If you encounter "401 Unauthorized" errors, ensure your PyPI credentials are correct and you have the necessary permissions.
- If your README isn't rendering correctly on PyPI, check for syntax errors in your Markdown.
- If you need to remove a mistakenly uploaded version, you can do so through the PyPI web interface, but you cannot re-upload a version with the same number.

Remember, once you publish a version to PyPI, you cannot modify or delete that specific version. Always be certain before uploading.

For more detailed information, refer to the [official Python Packaging User Guide](https://packaging.python.org/tutorials/packaging-projects/).
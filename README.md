# GitHub Actions Matrix Build Challenge

## Contact Information
**Email**: 23f3002003@ds.study.iitm.ac.in

## Project Overview
This repository demonstrates a modern CI/CD pipeline using GitHub Actions matrix builds with proper artifact management. The workflow builds across multiple platforms and Node.js versions in parallel.

## Matrix Configuration

The workflow uses a matrix strategy with the following variants:

- **Operating Systems**: Ubuntu, macOS, Windows
- **Node.js Versions**: 16, 18, 20
- **Total Matrix Jobs**: 7 parallel builds

### Matrix Combinations:
1. Ubuntu + Node 16 ✅
2. Ubuntu + Node 18 ✅
3. Ubuntu + Node 20 ✅
4. macOS + Node 18 ✅
5. macOS + Node 20 ✅
6. Windows + Node 18 ✅
7. Windows + Node 20 ✅

## Features

✨ **Parallel Execution**: All matrix variants run simultaneously
📦 **Artifact Management**: Each build uploads unique artifacts with the prefix `build-3bb22d8-`
🔍 **Build Tracking**: Contains step identifier `matrix-3bb22d8`
📊 **Build Summary**: Aggregates results from all matrix variants

## Workflow Structure

```
matrix-build.yml
├── matrix-build (7 parallel jobs)
│   ├── Checkout code
│   ├── matrix-3bb22d8 (identifier step)
│   ├── Setup Node.js
│   ├── Generate build artifacts
│   ├── Test build
│   └── Upload artifact (build-3bb22d8-<variant>)
└── summary (runs after all builds)
    ├── Download all artifacts
    └── Display summary
```

## Artifacts Generated

Each matrix job generates the following artifacts:

- `build-info.json` - Build metadata (OS, Node version, timestamp)
- `output.txt` - Build log output
- `app.js` - Sample Node.js application

**Artifact Naming Convention**: `build-3bb22d8-{os}-node{version}`

Examples:
- `build-3bb22d8-ubuntu-latest-node18`
- `build-3bb22d8-macos-latest-node20`
- `build-3bb22d8-windows-latest-node18`

## Getting Started

### Prerequisites
- GitHub account
- Git installed locally

### Setup Instructions

1. **Create a new GitHub repository**
   ```bash
   # Create a new directory
   mkdir matrix-build-challenge
   cd matrix-build-challenge
   
   # Initialize git
   git init
   ```

2. **Add workflow file**
   ```bash
   # Create workflow directory
   mkdir -p .github/workflows
   
   # Copy the matrix-build.yml file to .github/workflows/
   ```

3. **Add README with your email**
   ```bash
   # Edit README.md and replace with your email
   # Email: your.email@example.com
   ```

4. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Add matrix build workflow"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
   git push -u origin main
   ```

5. **Trigger the workflow**
   - The workflow runs automatically on push
   - Or manually trigger it from Actions tab → "Matrix Build with Artifacts" → "Run workflow"

## Viewing Results

### Check Workflow Status
1. Go to your repository on GitHub
2. Click on "Actions" tab
3. Select the latest workflow run
4. View the matrix visualization showing all parallel jobs

### Download Artifacts
1. Scroll to the bottom of the workflow run page
2. See all artifacts listed (7 artifacts total)
3. Click any artifact to download and inspect

### View Build Summary
- Each matrix job shows a summary in the workflow log
- The final "Build Summary" job aggregates all results

## Validation Checklist

✅ At least 3 successful matrix jobs (we have 7)
✅ At least 3 artifacts with prefix `build-3bb22d8` (we have 7)
✅ All artifacts contain actual content (JSON, text, JS files)
✅ Step identifier `matrix-3bb22d8` present in workflow
✅ README.md file with email address

## Technical Details

### Matrix Strategy
```yaml
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest, windows-latest]
    node-version: [18, 20]
    include:
      - os: ubuntu-latest
        node-version: 16
```

### Artifact Upload
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: build-3bb22d8-${{ matrix.os }}-node${{ matrix.node-version }}
    path: build/
```

## Troubleshooting

**Workflow not triggering?**
- Ensure the workflow file is in `.github/workflows/` directory
- Check branch names match (main vs master)
- Try manual trigger via workflow_dispatch

**Artifacts not uploading?**
- Verify build directory exists
- Check file paths in upload action
- Ensure files have content

**Matrix jobs failing?**
- Review logs for specific matrix variant
- Check Node.js version compatibility
- Verify shell commands work on target OS

## Benefits of Matrix Builds

🚀 **Speed**: Parallel execution reduces total build time
🔄 **Coverage**: Test across multiple environments simultaneously
📦 **Consistency**: Same workflow configuration for all variants
🐛 **Early Detection**: Find platform-specific issues quickly

## License

MIT License - Feel free to use this workflow in your projects!

## References

- [GitHub Actions Matrix Documentation](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs)
- [actions/upload-artifact@v4](https://github.com/actions/upload-artifact)
- [actions/download-artifact@v4](https://github.com/actions/download-artifact)

---

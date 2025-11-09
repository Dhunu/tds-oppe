# Multi-Platform Matrix Build with GitHub Actions

This repository demonstrates a GitHub Actions workflow with matrix build strategy and artifact management.

## Workflow Features

- **Matrix Strategy**: Builds across 3 operating systems (Ubuntu, macOS, Windows) and 2 Node.js versions (18, 20)
- **Parallel Execution**: 6 jobs run in parallel (3 OS × 2 Node versions)
- **Build Artifacts**: Each job generates unique artifacts with build information
- **Artifact Naming**: All artifacts follow the pattern `build-cf4246d-<variant>`

## Matrix Configuration

The workflow uses a matrix with:
- **Operating Systems**: `ubuntu-latest`, `macos-latest`, `windows-latest`
- **Node.js Versions**: `18`, `20`

This creates 6 parallel build jobs that each:
1. Checkout the code
2. Setup the specified Node.js version
3. Execute the step with identifier `matrix-cf4246d`
4. Generate build information files
5. Create JSON output with platform details
6. Upload artifacts with the required naming convention

## Artifacts

Each build job uploads an artifact containing:
- `build-info.txt`: Build metadata (OS, Node version, timestamp, runner info)
- `dist/build-output.json`: JSON output with platform details
- `dist/build-status.txt`: Build status message

## Contact

Email: 22f1001342@ds.study.iitm.ac.in

---

## Triggering the Workflow

The workflow can be triggered by:
- Pushing to `main` or `master` branch
- Creating a pull request
- Manual dispatch from the Actions tab

To trigger manually:
1. Go to the "Actions" tab in your GitHub repository
2. Select "Multi-Platform Matrix Build" workflow
3. Click "Run workflow"

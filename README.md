# CSCI313 — Lab 03: Build Automation and CI/CD

## Objective
Demonstrate continuous integration with GitHub Actions using a Python calculator. The source is checked out, Python is configured, the source is compiled and the automated tests run whenever changes are pushed to `main` or `master`, or a pull request targets either branch. Manual runs are also supported.

## Project files
- `calculator.py`: command-line calculator and reusable `calculate()` function.
- `tests/test_calculator.py`: 23 unit tests, including positive, negative, decimal and zero values, plus invalid operations and operands.
- `.github/workflows/ci.yml`: GitHub Actions CI configuration.
- `evidence/`: actual local execution logs for compilation, tests, CLI and an isolated failing-test demonstration.

## Run locally
Python 3.12 is configured for CI. No third-party Python packages are required.

```sh
python calculator.py
python -m compileall -q calculator.py tests
python -m unittest discover -s tests -v
```

Example: select `+`, enter `5` and `3`, and the result is `8.0`. Enter `exit` at the operation prompt to quit.

## CI workflow
Source checkout → Python setup → compilation → unit tests.
The workflow fails if compilation or any test fails. GitHub Actions displays the execution result in the Actions tab.

## Publish and verify on GitHub
1. Create an empty GitHub repository, for example `CSCI313-Lab03` (no generated README or .gitignore).
2. Extract this archive and open the `CSCI313-Lab03` folder in a terminal.
3. Run the following commands, replacing the example URL with your own repository URL:

```sh
git init -b main
git add .
git commit -m "Complete CSCI313 Lab 03 calculator CI"
git remote add origin https://github.com/YOUR-USERNAME/CSCI313-Lab03.git
git push -u origin main
```

4. Open the repository on GitHub, select **Actions**, then **Calculator CI** and the latest run.
5. Confirm that the compilation and unit test steps are green. Capture a screenshot of the actual run and submit it with your repository link if requested.

## Results and scope
The supplied calculator and unit tests have been retained. The workflow adds a compilation step and explicit read-only permissions. Local execution logs are included. The failing-test demonstration uses an isolated copy with an intentional addition defect; the delivered calculator is not defective.

The lab slides describe CI/CD conceptually but do not specify a separate deployment target, task rubric or submission format. This project demonstrates CI; no production deployment is configured. A hosted GitHub Actions run has not been performed here and must be verified after publishing.

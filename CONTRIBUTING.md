# Contributing to Ensure4j

Thank you for your interest in contributing to **Ensure4j**! Open source contributions maximize the collective value,
reliability, and developer experience of the library. Whether you are fixing a bug, proposing a new precondition check,
improving documentation, or adding tests, your help is warmly welcomed and appreciated.

This guide outlines the workflow and standards to make contributing efficient and enjoyable.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Ways to Contribute](#ways-to-contribute)
- [How to Fork and Contribute](#how-to-fork-and-contribute)
- [Development Setup](#development-setup)
- [Submitting a Pull Request](#submitting-a-pull-request)

---

## Code of Conduct

We are committed to providing a welcoming, constructive, and inclusive environment. Please treat all maintainers and
contributors with respect, professionalism, and kindness.

---

## Ways to Contribute

There are many ways to contribute to Ensure4j:

1. **Reporting Bugs**: Open an issue describing the bug, including steps to reproduce, the expected behavior, and the
   actual behavior.
2. **Suggesting New Features / Preconditions**: If you have an idea for a new precondition utility or feature, please
   open an issue first to discuss the design, naming, and use cases.
3. **Improving Documentation**: Enhance Javadocs, fix typos, or clarify guides (such as `README.md` or
   `DEVELOPMENT_SETUP.md`).
4. **Expanding Examples**: Add practical usage patterns in the [`examples`](examples) module.
5. **Writing Tests**: Increase coverage or add edge-case unit tests in [`lib`](lib).
6. **Code Contributions**: Implement approved features, fixes, or optimizations in the core library under [`lib`](lib).

---

## How to Fork and Contribute

We follow the standard GitHub Fork & Pull Request workflow. Below is a step-by-step guide:

### 1. Fork the Repository

Navigate to the [Ensure4j repository](https://github.com/mangila/ensure4j) on GitHub and click the **Fork** button in
the upper-right corner to create a copy under your GitHub account.

### 2. Clone Your Fork

Clone your forked repository to your local development machine:

```bash
git clone https://github.com/<your-username>/ensure4j.git
cd ensure4j
```

### 3. Configure Upstream Remote

Set up a remote tracking branch pointing to the original repository to easily keep your fork synchronized:

```bash
git remote add upstream https://github.com/mangila/ensure4j.git
git fetch upstream
```

### 4. Create a Feature Branch

Always create a dedicated feature branch from the latest `main` branch before making changes:

```bash
git checkout main
git pull upstream main
git checkout -b feature/your-feature-name
```

Use descriptive branch names, such as `fix/null-check-boundary` or `feature/in-range-checks`.

### 5. Set Up the Environment & Make Changes

Follow the [Development Setup](#development-setup) section to configure Mise and pre-commit hooks.

### 6. Verify and Format

Ensure all tests pass and code formatting adheres to the Google Java Style Guide:

```bash
# Run tests
mise run test
```

### 7. Commit Your Changes

Commit with conventional commits format using the scopes

- feat
- chore
- docs
- test

### 8. Push to Your Fork

Push your feature branch to your GitHub fork:

```bash
git push -u origin feature/your-feature-name
```

### 9. Open a Pull Request

1. Navigate to your fork on GitHub.
2. Click **Compare & pull request**.
3. Target the `main` branch of `mangila/ensure4j`.
4. Provide a clear title and description explaining what was changed and why (reference any related issue numbers, e.g.,
   `Closes #12`).
5. Ensure all continuous integration (CI) checks pass.

---

## Development Setup

The project uses [Mise](https://mise.jdx.dev/) for managing toolchains (Java 17, Maven, Python).

For detailed setup instructions, see [DEVELOPMENT_SETUP.md](DEVELOPMENT_SETUP.md).

Quick setup:

```bash
# Trust and install tool dependencies
mise trust
mise install

# (Optional) Install Python pre-commit hooks
pip install -r requirements.txt
pre-commit install
```

---

## Submitting a Pull Request

Before submitting your PR, please verify:

- [ ] Code is formatted with `mise run format`.
- [ ] Relevant unit tests have been added and all tests pass with `mise run test`.
- [ ] Javadocs and `@Contract` annotations are in place for any new public methods.
- [ ] Commit following conventional commit format
- [ ] The PR description references any related issues.

Thank you for helping make **Ensure4j** better for everyone!

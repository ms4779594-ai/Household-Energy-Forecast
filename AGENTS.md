# Project-Specific Rules

## Context
This project is about predicting household energy consumption based on historical data. The goal is to build machine learning models that forecast energy usage and provide actionable insights.

## Development Workflow
1. **Virtual Environment**: All python code should run within the `venv` virtual environment.
2. **Version Control**: Git is initialized. Commit frequently using standard commit prefixes:
   - `feat:` for new features (e.g., adding a new model).
   - `fix:` for bug fixes.
   - `docs:` for documentation updates.
   - `refactor:` for code restructuring.
   - `chore:` for maintenance tasks, dependency updates, etc.
3. **Coding Standards**:
   - Write clear, documented, and modular Python code.
   - Follow standard PEP 8 naming conventions.
   - Ensure reproducibility by setting random seeds where appropriate (e.g., in `train_test_split` and models).
4. **Data Handling**:
   - Missing data (often represented as `?` in this dataset) needs careful imputation or dropping.
   - Time-series aspects (Date and Time parsing) are critical for feature engineering.

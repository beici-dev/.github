# Contributing

Issues and pull requests are welcome in any of the beici-dev repositories.

## Before you open a pull request

- Read the repository README: it states the scope and the known limitations.
- Run the test suite locally. Most Python projects use:

  ```bash
  PYTHONPATH=src python3 -m unittest discover -s tests -v
  ```

- Keep a change focused; one concern per pull request.
- Add a test for a behaviour change, not only for a new function.

## Data and privacy

- Do not include personal information, private datasets, sample coordinates or credentials in issues, pull requests or test fixtures.
- Use synthetic or openly licensed data in examples.

## Licensing

Contributions are accepted under the licence of the repository (MIT unless stated otherwise).

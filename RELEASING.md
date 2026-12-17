
# Releasing pydplace

- Change version to the new version number in `pyproject.toml`

- Do platform test:
  ```shell
  tox -r
  ```

- Make sure `ruff` passes:
  ```shell
  ruff check src/
  ```
  
- Commit your change of the version number:
  ```shell
  git commit -a -m "release <VERSION>"
  ```

- Create a release tag:
  ```shell
  git tag -a v<VERSION> -m "<VERSION> release"
  ```

- Release to PyPI:
  ```shell
  rm dist/*
  python -m build -n
  twine upload dist/*
  ```

- Push to GitHub:
  ```shell
  git push origin
  git push --tags origin
  ```

- Increment the version number and append `.dev0` to start the new development cycle in `pyproject.toml`

- Commit/push the version change:
  ```shell
  git commit -a -m "bump version for development"
  git push origin
  ```

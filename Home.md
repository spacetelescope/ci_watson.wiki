## Release procedure

Tag on local repo
```
git fetch upstream
git checkout master
git rebase upstream/master
git tag <version>
```
where `<version>` is a semantic version, such as `0.4.1`.

Build the wheel
```
git clean -xdf
python setup.py bdist_wheel
```
Check that the build installs and is valid for PyPi
```
conda create -n ci_watson_test python -y
conda activate ci_watson_test
pip install dist/*.whl
pytest
conda deactivate
twine check dist/*
```
Then upload to PyPi
```
twine upload dist/*.whl
```
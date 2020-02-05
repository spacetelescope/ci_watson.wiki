## Release procedure

Tag on local repo
```
git fetch upstream
git checkout master
git rebase upstream/master
git tag -a <version> -m "Tagging v<version>"
```
where `<version>` is a version, such as `0.4`.

Build the wheel
```
umask 0022
chmod -R a+Xr .
git clean -xdf
python -m pep517.build --binary .
```
Install the build (with test dependencies) into fresh conda environment
```
conda create -n ci_watson_test python -y
conda activate ci_watson_test
pip install dist/ci_watson-<version>-py3-none-any.whl[test]
```
Run the tests on installed version and check it is valid for PyPi
```
pytest --slow --bigdata
conda deactivate
twine check dist/*
```
Then push the new tag (which is <version>) to Github and upload to PyPi
```
git push upstream <version>
twine upload dist/*.whl
```
Annotate the release on Github

https://github.com/spacetelescope/ci_watson/releases

and then update the `astroconda` build recipe to point to the latest release

https://github.com/astroconda/astroconda-contrib/blob/master/ci-watson/meta.yaml
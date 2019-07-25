1. Create a new tag: `git tag v0.3.3; git push --tags`
1. Upload to [PyPI](https://pypi.org/):
   ```
   pip install --upgrade twine wheel
   python setup.py bdist_wheel --universal sdist
   twine upload dist/*
   ```
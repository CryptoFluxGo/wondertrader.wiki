# How to Test Modules in C++

## Build
To build `wondertrader` for release, run
 
```bash
cd src
build_release.sh
``` 

This will generate a folder named `build_all` in the working directory. The compiled libraries and executable are under `./build_all/build_YOUROS/Release/bin`.

## Test Build Example

1. To test the build example, for example to test the `WtBtRunner` module, we can go to its build directory first:

```bash
cd ./build_all/build_x64/Release/bin/WtBtRunner
```

2. Copy the configuration file to the testing directory
The configuration files are: 
- `dist/WtBtRunner/configbt.yaml`
- `dist/WtBtRunner/logcfgbt.yaml`

3. Modify the paths as defined in the `.yaml` files.
4. Run test
```bash
./WtBtRunner -c configbt.yaml -l logcfgbt.yaml
```

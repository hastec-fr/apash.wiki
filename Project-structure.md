<div align='center' id='apash-top'>
  <a href='https://github.com/hastec-fr/apash'>
    <img alt='apash-logo' src='./assets/apash-logo.svg'/>
  </a>

  # Apash
</div>
<br/>


## Folder hierarchy
The following folder hierachy must be respected:

| Folder   | Brief                                             |
-----------|---------------------------------------------------|
|assets    | Resources about the project like images and minified versions.  |
|cache     | List of dependecies per library.  |
|doc       | ⚠️ NO MANUAL UPDATE in this folder. <br/>Auto-generated documentation relative to the code version.|
|docker    | Docker files generating container with the desired shell version. |
|spec      | Specification how the function should work. It drives and check the development. |
|src       | Source files of the libraries |
|tmp       | Temporary files (currently only for compatibility matrix) not essential and can be remove at any time. |
|utils     | Apash utilities (installer/uninstaller...). |

<br/>
<br/>

## Call Stack
### Apash Library
```
  $HOME/.bashrc (startup script which define the $APASH_HOME_DIR)
    |--> . $APASH_HOME_DIR/.apashrc     (configuration modifiable by the user)
    |--> . $APASH_HOME_DIR/apash.source (for internal use, should not be modified)
          |--> . $APASH_HOME_DIR/src/fr/hastec/apash.sh     (internal variables)
          |--> . $APASH_HOME_DIR/src/fr/hastec/apash.import (import function)
```
Once it is source, the user can call the import function which will source the desired library.
```bash
apash.import "fr.hastec.apash.commons-lang.StringUtils.lowerCase"
# Import the corresponding source in $APASH_HOME_DIR/src/
# $APASH_HOME_DIR/src/fr/hastec/apash/commons-lang/StringUtils/lowerCase
```

## Apash Minified library
No source pre-required, this minified library work in standalone. But the library does not bring the apash command.

## Apash Command
```
The startup script should be sourced first as described above (.bashrc, .zshenv ...).

apash (main script using default shell interpreter, trigger the desired shell).
  |--> apash.$APASH_SHELL (Redirect to the desired shell).
      |=> apash.zsh (source apash.bash)
      |=> apash.bash (determine the action to realize)
          |--> cache:  src/fr/hastec/apash.cache
          |--> check:  src/fr/hastec/apash.check
          |--> doc:    src/fr/hastec/apash.doc
          |--> docker: docker
          |--> test:
               |--> no arg: shellspec
               |--> --compatibility: src/fr/hastec/apash.compatibility
          |--> help (search the corresponding library with find).
          |--> source: apash.source
```

The internal organisation of apash.bash is the following:
```bash
#   The code is split in 4 levels to execute the logic:
#   0. apashExecuteCommand (Embedded main execution flow)
#     1.|-> apashParseCommandArgs
#     1.|-> apashExecuteAction
#         2.|-> apashExecute<Action>
#             3.|-> apashParse<Action>Args
#             3.|-> Execute related subactions
```

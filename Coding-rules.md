<div align='center' id='apash-top'>
  <a href='https://github.com/hastec-fr/apash'>
    <img alt='apash-logo' src='./assets/apash-logo.svg'/>
  </a>

  # Apash
</div>
<br/>

# Naming convention
## Packages 
In the directory "src", intermediate directories correspond to packages. Their names must:
- Not contain dots ".", spaces and underscores.
- Be in lower case
- Have a top level domain (reversed) refering to the organization handlind the source.
  For the moment, it is under "fr.hastec.apash" and we will introduce new domains on a case-by-case basis.
Example:
```bash
fr.hastec.apash.commons-lang
```

## Classes
The leaf directories correspond to Classes. Their names must:
- Not contain ".", spaces and underscores.
- Be in CamelCase.
- Unique in all defined classes. For example, no two StringUtils classes could be declared.
Each directory class must have an associated script named <Package>.sh
Example:
```bash
StringUtils     # Last directory containing methods
StringUtils.sh  # Global script containing variables for the package and do the link in the documentation.
```
For Types (like Integer, Long...), the class directory is optional and could only contain the script if no method required.
This file should not have logic inside, but only declarations.

## Methods
The leaf files correspond to Methods. Their names must:
- Indicate which shell is concerned by the script (.sh: default, .zsh, .bash...)
- Indicate a version relative to the shell if necessary. The version is separated by an underscore and numbers separated by dots.
Example:
```bash
lowerCase.sh          # Default script picked up by the import when no shell or version match.
lowerCase.bash        # Pick this file when the APASH_SHELL is bash.
lowerCase.bash_4.2.53 # Pick this file when the APASH_SHELL is bash and 
                      # APASH_SHELL_VERSION lower than 4.2.53.
                      # NOT RECOMMENDED, because if a 4.2.54 is released, the file is not picked.
lowerCase.bash_4.2    # It is preferable to avoid the last patch number in order to take patched versions into account (specifically for the latest version).
```

## Import
The apash.import function allows to source a library according to the shell and its version.
Because it could take time to resolve and load dependencies, a cache system is put in place.
The cache presents the list of dependencies required by the library and hence, skips the first resolution step.

### Step 1
For each argument provided to the import, it resolves which generic libraries (.sh) should be loaded.
Example:
```bash
# Should load $APASH_HOME_DIR/src/fr/hastec/apash/commons-lang/ArrayUtils/removeAll.sh
apash.import fr.hastec.apash.commons-lang.ArrayUtils.removeAll

# Should load $APASH_HOME_DIR/src/fr/hastec/apash/lang/Math/*.sh
apash.import fr.hastec.apash.commons-lang.Math
```

### Step 2
For each source provided by the step 1 (there can be many in the case of package), it determines which version
of this library should be used (.zsh, .bash_4.2 ...).

### Step 3
Once the version is determined, it checks if a cache exists. If that's the case, instead of sourcing directly
the library, it loops on the list of the cache. If the cache is not activated, then it sources directly.
The library itself calls the import recursively until all necessary libraries are sourced.

### Usage
Three options exist and must be provided in alphabetic order.
| option | description   |
|--------|---------------|
| -f     | Force the import of the element even it has been already imported (not recursive).|
| -n     | Disable cache. Import are done recursively with apash.import calls.           |
| -s     | Display which library is imported.                                               |

For a raw import and displaying all the dependencies, the following command can be used:
```bash
apash.import -f -n -s fr.hastec.apash.lang.Math.abs
# $APASH_HOME_DIR/src/fr/hastec/apash/lang/Integer.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/commons-lang/BashUtils/getFunctionName.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/commons-lang/BashUtils/getParentFunctionName.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/message.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/debug.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/error.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/fatal.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/in.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/info.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/out.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/trace.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/warn.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/commons-lang/NumberUtils/isParsable.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/commons-lang/BashUtils/isCommandValid.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/lang/Math/min.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/util/Log/ex.sh
# $APASH_HOME_DIR/src/fr/hastec/apash/lang/Math/abs.sh
```

## Doc files
Files in doc directory must follow the same naming convention as the one in the src directory.
This is automatically maintained by the doc action. For each .sh, a .md file is generated.
The documentation does not care about other extensions (.zsh, .bash...).
There are a few exceptions:
- src/fr/hastec/apash.* are not reported. They are utility tools which will certainly be moved in the future.
- doc/fr/hastec/apash[CF]*.md The compatibility table and the fullSummaryTable are generated by the doc action and don't have a corresponding .sh.
Example:
```bash
lowerCase.md
```

## Spec files
Files in doc directory must follow the same naming convention as the one in the src directory.
For each .sh in src directory, there must be a corresponding _spec.sh file.
Example:
```bash
lowerCase_spec.sh
```

## Docker files
Docker files must contain the relative shell and if it should preload all the functions (preloaded).
Example:
```bash
apash-<shell>[-preloaded].dockerfile
apash-bash.dockerfile                 # Functions must be imported.
apash-bash-preloaded.dockerfile       # All functions are ready to use.
```

## Minified files
Minified files must contain the relative shell and the corresponding version of this shell.
Example:
```bash
apash-<shell>[_<version>]-min.sh
apash-bash-min.sh       # Minified version for bash (greater than any other declared version).
apash-bash_4.2-min.sh   # Should be used for bash 4.2 and lower (does not exist for the moment).
```

## Main files
Main script files must contain the relative shell.
Example:
```bash
apash.bash
```

## Functions
Functions should have the concatenation of their parent package and their class.
Example:
```bash
src/bash/fr/hastec/apash/commons-lang/StringUtils/lowerCase.sh
StringUtils.lowerCase(){ ... ; }
```

## Variables
GLOBAL variables (used accross multiple files) must be in uppercase \${ALL_CAPS}.
Local variables must be in camelCase \${inVar}
The local variable names should determine their goal in/out/io (in&out).
When a nameRef is present in the function (local -n), then all variables must be prefixed with "apash_" to prevent name collision even for the 'none ref' which could create a collision too.
In addition for nameref itself, the package and the class should be prefixed too.
Example:
```bash
local -n apash_ArrayUtils_clone_inArrayName="$1"    # When it's a nameref itself.
local apash_myVar="$2"                              # When it's a variable inside a function having nameref.

########################
local inMyVar="$1"                                  # When no nameref is present in the file.
```
Implicitly, it is not recommended to use variable named "apash_" outside the library.

# Coding Rules
## Shebang
All scripts should have a shebang (except files *_spec.sh).
Use relative shell having by default #!/usr/bin/env bash (to have benefit of shellcheck).
No direct access to the interpreter like #!/usr/bin/zsh.

## Substitution
Always use $() instead of backquotes ``.

## Variables
Use the statement "local" for each variable used in a function.<br/>
The explicit statement "local -a" is required for array declaration in strict mode.

## Comments
Documentation is generated from file headers.
Thank you for following the template in assets/templates/apashCommentTemplate.sh.
Full templates are not required for declined versions per shell. It's only mandatory for .sh file representing the function.
Documented comments are between the flags ##/ and #/
```bash
##/
#  My first comment line
#  My second comment line
#/
```

## Encoding and format
  - Use UTF8 encoding without BOM.
  - Use Line Feed (LF) as End Of Line (EOL): "\n".
  - Let a blank line at the end of a file. It's for old tools and minification.

# Pratices
Use [shellcheck](https://github.com/koalaman/shellcheck#user-content-installing)
and have a look on:
- https://mywiki.wooledge.org/BashGuide/Practices
- https://mywiki.wooledge.org/BashFAQ
- https://mywiki.wooledge.org/BashPitfalls (the whole website is interesting).


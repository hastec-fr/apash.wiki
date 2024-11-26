# Folder hierarchy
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

# Naming convention
## Packages 
In directory "src", intermediate directories correspond to packages. Their names must:
- Not contain dots ".", spaces and underscores.
- Be in lower case
- Have a top level domain (reversed) refering to the organization handlind the source.
  For the moment, it is under "fr.hastec.apash" and we will case by case how to introduce new domains.
Example:
```bash
fr.hastec.apash.commons-lang
```

## Classes
The leaf directories correspond to a Classes. Their names must:
- Not contain ".", spaces and underscores.
- Be in CamelCase.
- Unique in all defined classes. By example, no two StringUtils classes could be declared.
Each directory classe must have an associated script named <Package>.sh
Example:
```bash
StringUtils     # Last directory containing methods
StringUtils.sh  # Global script containing variables for the package and do the link in the documentation.
```
For Type (like Integer, Long...), the class directory is optional and could have only the script if no method required.
This files should not have logic inside, but only declarations.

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
                      # NOT RECOMMANDED, because if a 4.2.54 is out, the file is not picked.
lowerCase.bash_4.2    # So prefer to avoid the last patch number in order to take patched versions into account (specially for latest version).
```

## Import
The apash.import function allow to source a library according to the shell and its version.
Because it could take time to resolve and load dependencies, a system of cache is present.
The cache present the list of dependencies required by the library and so skip the first resolution step.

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
For each source provided by the step 1 (can be many in the case of package), then determine which version
of this library should be used (.zsh, .bash_4.2 ...).

### Step 3
Once the version is determine, it checks if a cache exist. If it's the case, instead of sourcing directly
the library, it loop on the list of the cache. It the cache is not activated, then it source directly.
The library call itself the import recursively until all necessary libraries are sourced.

### Usage
Three options exists and must be provided in alphabetic order.
| option | description   |
|--------|---------------|
| -f     | Force the import of the element even it has been already imported (not recusive).|
| -n     | Disable cache. Import are realized recusively with apash.import calls.           |
| -s     | Display which library is imported.                                               |

For a raw import and displaying all dependecies the following command can be used:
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
Files in doc directory must following the same naming convention than the one in src directory.
This is automatically maintained by the doc action. For each .sh, a .md file is generated.
The documentation does not care about other extensions (.zsh, .bash...).
Few exceptions:
- src/fr/hastec/apash.* are not reported. It is utility tools which will certainly moved in future.
- doc/fr/hastec/apash[CF]*.md The compatibility table and the fullSummaryTable are generated by the doc action and don't have corresponding .sh.
Example:
```bash
lowerCase.md
```

## Spec files
Files in doc directory must following the same naming convention than the one in src directory.
For each .sh in src directory, a _spec.sh file must correspond.
Example:
```bash
lowerCase_spec.sh
```

## Docker files
Docker file must contain the relative shell and if it preloads all functions (preloaded).
Example:
```bash
apash-<shell>[-preloaded].dockerfile
apash-bash.dockerfile                 # Functions must be imported.
apash-bash-preloaded.dockerfile       # All functions are ready to use.
```

## Minified files
Minified file must contain the relative shell and the corresponding version of this shell.
Example:
```bash
apash-<shell>[_<version>]-min.sh
apash-bash-min.sh       # Minified version for bash (greater than any other decalred version).
apash-bash_4.2-min.sh   # Should be used for bash 4.2 and lower (does not exist for the moment).
```

## Main files
Main script file must contain the relative shell.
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
Local variables name should determine their goal in/out/io (in&out).
When a nameRef is present in the function (local -n), then all variables must be prefixed with "apash_" prevent name collision even for the none ref which could create a collision too.
In addition for nameref itself, the package and the class should be prefixed too.
Example:
```bash
local -n apash_ArrayUtils_clone_inArrayName="$1"    # When it's a nameref itself.
local apash_myVar="$2"                              # When it's variable inside a function having nameref.

########################
local inMyVar="$1"                                  # When no nameref present in the file.
```
Implicitly, it is not recommended to use variable named "apash_" outside the library.

# Coding Rules
## Shebang
All script should have a shebang (except files *_spec.sh).
Use relative shell with by default #!/usr/bin/env bash (to have benefit of shellcheck).
No direct access to the interpreter like #!/usr/bin/zsh.

## Substitution
Always use $() instead of backquotes ``.

## Variables
Use the statement "local" for each variable use in a function.<br/>
The explicit statement "local -a" is required for array declaration in strict mode.

## Comments
Documentation is generated from file headers.
Thanks to follow the template in assets/templates/apashCommentTemplate.sh.
Full template is no required for declined version per shell. It's only mandatory for .sh file representing the function.
Documented comments are between flags ##/ and #/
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
- https://mywiki.wooledge.org/BashPitfalls (the whole site is interesting).


<div align='center' id='apash-top'>
  <a href='https://github.com/hastec-fr/apash'>
    <img alt='apash-logo' src='./assets/apash-logo.svg'/>
  </a>

  # Apash
</div>
<br/>

# How to contribute ?
Thank you for your interest. Please find below the steps required to make a contribution. <br/>
Note that the generic github workflow is at the following [location](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project)
([fr](https://docs.github.com/fr/get-started/exploring-projects-on-github/contributing-to-a-project)).

Please note you can start a discussion on [github](https://github.com/hastec-fr/apash/discussions) or join the discord [channel](https://discord.com/channels/1291400145665003632/1291400146105663548).

## Step 1 - Fork and Clone
1. Fork the repository using github "https://github.com/hastec-fr/apash/fork"
Uncheck the option "Copy the main branch only" if you want the latest integration branch:
e.g. APASH_INT_0.3.0

Alternatively, you can use github CLI:
```bash
gh repo fork "hastec-fr/apash"
```

2. Clone your repository (forked) by adapting the command:
```bash
git clone "https://github.com/<myself>/apash.git"
```

3. Go on the desired branch (or remain on main if it was the chosen one).
```bash
# git checkout <mybranh>
git checkout APASH_INT_0.3.0
```


## Step 2 - Configuration (if not already)
If you've never installed apash before, initialize the startup scripts by using the command in the workspace directory:

Create the startup scripts if they do not exist
```bash
[ ! -f "$HOME/.bashrc" ]       && touch $HOME/.bashrc
[ ! -f "$HOME/.bash_profile" ] && touch $HOME/.bash_profile
```

From your current workspace, add apash lines to the startup script.
```bash
./apash init --post-install
```

Create a symbolic link to point to your workspace directory (default directory).<br/>
When using "Git bash", it is preferable to create the symlink with powershell.<br/>
Because ln could copy instead of creating a link.
```powershell
# With a powershell having developer or admin rights, in the apash directory:
New-Item -Path "$HOME/.apash" -ItemType "SymbolicLink" -Value "$PWD"
```

Otherwise:
```bash
ln -s "$PWD" "$HOME/.apash"
```

Otherwise you have to play with the variable APASH_HOME_DIR in the startup script by changing its value with your current workspace (to take it into account).

## Step 3 - Install shellspec (if not done already)
```bash
curl -fsSL "https://git.io/shellspec" | sh -s -- --yes
echo "PATH=\$PATH:\$HOME/.local/bin" >> "$HOME/.bashrc"
```

Then **open a new terminal** to access apash features and test if it's working:
```bash
apash test $APASH_HOME_DIR/spec/fr/hastec/apash/lang/Math/abs_spec.sh
```

## Step 4 - Developments
  In the case of new feature, have a look at the Apache commons library if it exists to reproduce the same documentation (and a similar prototype). Find below an example of how to develop a new function **but adapt it with your own function**.
  
  * 4.1 - Create your package.
    ```bash
    mkdir -p src/fr/hastec/apash/commons-io/FileNameUtils
    ```
  	
  * 4.2 - Create your method.
    ```bash
    cp $APASH_HOME_DIR/assets/templates/apashCommentTemplate.sh \
        $APASH_HOME_DIR/src/fr/hastec/apash/commons-io/FileNameUtils/getExtension.sh
    ```
	
  * 4.3 - Develop the function making sure to modify comments and imports.
  
  * 4.4 - Develop the corresponding tests.
    ```bash
    mkdir -p $APASH_HOME_DIR/spec/fr/hastec/apash/commons-io/FileNameUtils/
    cp $APASH_HOME_DIR/assets/templates/apashSpecTemplate_spec.sh \
        $APASH_HOME_DIR/spec/fr/hastec/apash/commons-io/FileNameUtils/getExtension_spec.sh
    ```
	
  * 4.5 - Test your import and if the function can be called.
    ```bash
    apash.import "fr.hastec.apash.commons-io.FileNameUtils.getExtension"
    ```

  * 4.6 - Create the cache to speed up the import operation.
    ```bash
    apash cache "fr.hastec.apash.commons-io.FileNameUtils.getExtension"
    ```

  * 4.7 Execute the tests:
    ```bash
    apash test "$APASH_HOME_DIR/spec/fr/hastec/apash/commons-io/FileNameUtils/getExtension_spec.sh"
    ```
	
  * 4.8 Commit your work.
    ```bash
    git commit -m "Add function FileNameUtils.getExtension"
    ```
  
  * 4.9 Push your work on the fork.
    ```bash
    git push
    ```
  
## Step 5 - The pull request.
  * 5.1 - Go back to your github fork and click on the button **"Contribute"**.<br/>
  Choose the corresponding integration branch (by example APASH_INT_0.2.0).<br/>
  Enter the relative title and, if necessary, a description.<br/>
  Example: Add function FileNameUtils.getExtension<br/>
  Click on the button Create pull request (Keep Allow edits by mainteners checked by default).
  
  * 5.2 - Stay aware about feedbacks of the mainteners.

You're done, if you're at this step, really THANK YOU for your contribution.
Don't forget giving a star, it could help a lot !!

No need to create the documentation, it should be done globally.

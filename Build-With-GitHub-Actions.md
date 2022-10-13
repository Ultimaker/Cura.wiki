# Making a build with GitHub Action

The **cura-installer** workflow will create an AppImage, dmg and nsis installer from the specified Conan
package of Cura. It consists of the following workflow:

1. Run `conan install cura ... -g PythonRunEnv ...` this will create a virtual Python environment from where it will install the `cura` conan package from our Artifactory and all of her dependencies.
2. Activate the newly created Python environment and run `pyinstaller`. Which will create a standalone directory structure, containing the used Python modules and shared libraries, It will create an executable `Ultimaker-Cura` from the `cura_app.py` and place it along the collected files.
3. Those collected files are then packaged according to the scripts in the `package` folder, which are installed along-side step 1 and are operating system specific. They're also signed for MacOS and Linux; Windows requires a physical key.
4. The installer is then stored as a GitHub Action build Artifact to be downloaded.

## Package versioning scheme
We use [semver](https://semver.org/) to determine the version of our Conan packages. On a push event to one of our repositories, such as Cura, the [conan-recipe-version](https://github.com/Ultimaker/Cura/blob/main/.github/workflows/conan-recipe-version.yml) workflow will look at that repo and create a conan package id based on the branch, the latest commit and the event that triggered the workflow, eq: commit, pull request, tag etc.

The following rules apply:
```mermaid
gitGraph
  commit id: "5.2.0" tag: "5.2.0" type: HIGHLIGHT
  commit
  commit id: "5.2.0-alpha+2@testing" type: HIGHLIGHT
  branch CURA-1234_feature_a
  checkout main
  commit
  commit id: "5.3.0-alpha+4@testing" type: HIGHLIGHT
  checkout CURA-1234_feature_a
  commit
  commit id: "5.3.0-alpha+4@cura_1234" type: HIGHLIGHT
  checkout main
  commit
  branch release/5.3
  commit id: "5.3.0-beta.1+6@stable" type: HIGHLIGHT
  commit
  commit id: "5.3.0-beta.1" tag: "5.3.0-beta.1" type: HIGHLIGHT
  checkout main
  commit id: "5.3.0-alpha+6@testing" type: HIGHLIGHT
  commit
  checkout release/5.3
  commit
  commit id: "5.3.0-beta.2+2@stable" type: HIGHLIGHT
  commit id: "5.3.0" tag: "5.3.0" type: HIGHLIGHT
  checkout main
  merge release/5.3
  commit id: "5.4.0-alpha+1@testing" type: HIGHLIGHT
  checkout release/5.3
  commit id: "5.3.1-beta.1+1@stable" type: HIGHLIGHT
```

## GitHub Action UI

![Screenshot 2022-08-22 at 15 23 04](https://user-images.githubusercontent.com/23387864/185933204-efe445ba-0009-4677-a3d1-c11f8700c7ef.png)

## Latest Everything 
If you want a build with all the latest branches on main then the default settings are what you want. 
The only change you need to make is ticking the "Create the Installer".

## Using Specific Branches

### Cura Conan Version (2) 
```bash
    cura/latest@ultimaker/cura_1234
```

### Conan args (3)
If you want to use the dependencies from a specific ticket you must specify them here.
```bash
    --require-override=uranium/latest@ultimaker/cura_1234
```

### Create the Installer (4)
You must check this if you want to get an executable from the Action. Otherwise, you will get a zipped folder of the executable contents instead.

## Example: Creating a build for a ticket.
This will generate a build for the ticket CURA-1234. This will use the CURA-1234 branch for both Cura &
Uranium
![Screenshot 2022-08-22 at 15 48 36](https://user-images.githubusercontent.com/23387864/185936963-3752ff7b-05ff-44db-9296-a5782201da77.png)

## Example: Creating a build for latest stable
![Screenshot 2022-10-06 at 09 57 44](https://user-images.githubusercontent.com/23387864/194250988-87b63235-ee50-4be8-965a-e46e7d705d96.png)

```
TODO: Should we add references to other pages in wiki (possibly pages intended for framework developers)? 
```

# Poseidon Dev Host
## Installation
In order to start developing Poseidon Applications, you should get **kognifai-poseidon-dev-host**. You can install from NPM globally:
```powershell
npm install kognifai-poseidon-dev-host –g
```

More details on: [Local Poseidon Host](https://kognifai.visualstudio.com/PoseidonNext/_wiki/wikis/PoseidonNext.wiki?wikiVersion=GBwikiMaster&pagePath=%2FPoseidon%20Next%2FGetting%20Started%2FLocal%20Poseidon%20Host)

## Hosting
After you've globally installed  **kognifai-poseidon-dev-host** you can start it with the following command:
```powershell
poseidon-dev-host --next
```

The console shows a message that it is now listening on http://localhost:8080. 
Opening the browser on this URL loads up the Poseidon Core.

# Installing test modules
There are several test modules that can be used as examples for the services provided by the framework. 
Start by creating an empty directory in your local work directory:
```powershell
mkdir c:\poseidon-apps\test-modules
cd c:\poseidon-apps\test-modules
```
You can use NPM to install the test modules:
```powershell
npm install kognifai-poseidon-authenticationservicetestpage
npm install kognifai-poseidon-authorizationservicetestpage
npm install kognifai-poseidon-configurationservicetestpage
npm install kognifai-poseidon-dashboardstestpage
npm install kognifai-poseidon-datetimeformattingservicetestpage
npm install kognifai-poseidon-loggingservicetestpage
npm install kognifai-poseidon-messageservicetestpage
npm install kognifai-poseidon-settingsservicetestpage
npm install kognifai-poseidon-statisticsservicetestpage
npm install kognifai-poseidon-timeseriestestpage
npm install kognifai-poseidon-toolsmenutestpage
npm install kognifai-poseidon-uomservicetestpage
```

You can now tell **poseidon-dev-host** to load these modules:
(Remember stop the **poseidon-dev-host** if it is currently running. You can do that by pressing Ctrl+C in the console)

```powershell
poseidon-dev-host --next C:\poseidon-apps\test-modules\node_modules
```
The last parameter specifies the directory in which **poseidon-dev-host** will look for modules. A module is considered a directory which contains a module manifest, so the rest of the subdirectories under node_modules (if any) will be ignored.
When the command is executed, the host should output a message listing all the modules' manifests it found, similar to:
```
Scanning modules in C:\poseidon-apps\test-modules\node_modules
                kognifai-poseidon-authenticationservicetestpage.manifest.json
                kognifai-poseidon-authorizationservicetestpage.manifest.json
                ... 
```
Open a browser at http://localhost:8080 in order to see the modules:

![image.png](.attachments/image-18c248bf-8ae7-445f-a2c6-99aae727fe3c.png)

## Looking at the module sources 
You can open the source code for each of the test modules in VS Code:
```powershell
code C:\poseidon-apps\test-modules\node_modules\kognifai-poseidon-authenticationservicetestpage
```
The test modules provide examples on how to use the services provided by the framework.

# Creating a new Poseidon Application
## Installing Yeoman
If you have not yet installed Yeoman, you can do so by executing this command:
```powershell
npm install -g yo
```

## Installing the Yeoman generator
You can install the **kognifai-poseidon** Yeoman generator from NPM:
```powershell
npm install -g generator-kognifai-poseidon
```

## Using the generator
(More details on: [Creating a package and module with Yeoman](https://kognifai.visualstudio.com/PoseidonNext/_wiki/wikis/PoseidonNext.wiki?wikiVersion=GBwikiMaster&pagePath=%2FPoseidon%20Next%2FDeveloper%20documentation%2FCreating%20a%20package%20and%20module%20with%20Yeoman))

You should use the generator in an empty directory:
```powershell
mkdir c:\poseidon-apps\modules\my-first-app
cd c:\poseidon-apps\modules\my-first-app
yo kognifai-poseidon:module
```
Follow the instructions of the generator to fill in the required information. After the generator completes, you will have a working simple application. 
- You can use VS Code to edit the source code
```powershell
code .
```
- You can use NPM scripts to build, lint, test:
```powershell
npm run build
npm run lint
npm run test
```

## Starting your application
You can start your application in the same way as the test modules. 
Point the **poseidon-dev-host** to the directory of your applications:
```powershell
poseidon-dev-host --next C:\poseidon-apps\modules
```
Open a browser at http://localhost:8080 in order to see your application:

![image.png](.attachments/image-033ab986-fa95-4569-ab25-151c74bca8e9.png)

## Running side-by-side with test modules
As NPM was used to install the test modules, they're located under the **c:\poseidon-apps\test-modules\node_modules** directory.
You can simply copy them to your new **C:\poseidon-apps\modules** directory, and you can have them loaded side-by-side with your newly created applications. 

![image.png](.attachments/image-13c57682-818a-4152-9f29-564db446b268.png)

## Using a framework service
```
TODO: add description on how to install a package and use a service provided by the framework
```

# Next Steps
```
TODO: add links to other wiki pages, e.g. pages describing services, etc.
```

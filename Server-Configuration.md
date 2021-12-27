The app needs Steam credentials and some other information to be able to log onto Steam and deploy the build. This information is stored in a configuration file that is specific to each Unity Cloud Build Target.  This is done by using the Target Name for the build:

<targetname>.cfg

For example, if the Unity Cloud Build Target Name in win64-master, then the configuration is loaded from win64-master.cfg.  The Node app ignores the BuildSuccess event if a matching cfg isn’t found.

Create configuration files inside the steam-deploy-public directory.

The contents of this file have to follow the below convention, with 1 line for each entry (no comments or blank lines):

steam_username
steam_password
build/content
build/output
../steamcmd/steamcmd.sh
../steam-deploy-public/build/app_build_XXXXXXX.vdf
build/content/version.txt
steam_appid.txt
build/content/_steam_dll_path

build/content is where the zipped build gets decompressed. Do not put anything in here as it gets removed and recreated before a build is made.

version.txt is a text file generated that contains the Unity Cloud Build “build number” and the Git commit hash.  You can use this in your app to display along with the Application.version from Unity.

Example From Poly Bridge 2:

<steam username here>
<password here>
build/content
build/output
../steamcmd/steamcmd.sh
../steam-deploy-public/build/app_build_1062160.vdf
build/content/version.txt
steam_appid.txt
build/content/Poly Bridge 2_Data/Plugins/x86_64/steam_api64.dll



The above example assumes a directory structure like this:

steamcmd
steam-deploy-public
steam-deploy-public/build
steam-deploy-public/build/content
Steam VDF Files
Uploading the build to Steam requires an app_build file and one or more depot files.

app_build_*.vdf
depot_build_*.vdf

Place these in the build directory, e.g., steam-deploy-public\build

The app_build file has a line for “setlive” that allows for activation on a specific branch. Note this is not allowed to be the default branch (Steam restriction).

app_build example:
"appbuild"
{
    "Appid"    "Your App Id"
    "Desc"        "Your Game Name"
    "Buildoutput"    ".\output\" 
    "Contentroot"    ""
    "setlive"        ""
    "preview"         "0"
    "local"        ""
    
    "depots"
    {
        "1234568" "depot_build_1234568.vdf"
    }
}

depot_build example:
"DepotBuildConfig"
{
    // Set your assigned depot ID here
    "DepotID" "1234568"

    // Set a root for all content.
    // All relative paths specified below (LocalPath in FileMapping entries, and FileExclusion paths)
    // will be resolved relative to this root.
    // If you don't define ContentRoot, then it will be assumed to be
    // the location of this script file, which probably isn't what you want
    "ContentRoot"    ".\content\"

    // include all files recursivley
  "FileMapping"
  {
      // This can be a full path, or a path relative to ContentRoot
    "LocalPath" "*"
    
    // This is a path relative to the install folder of your game
    "DepotPath" "."
    
    // If LocalPath contains wildcards, setting this means that all
    // matching files within subdirectories of LocalPath will also
    // be included.
    "recursive" "1"
  }

    // but exclude all symbol files  
    // This can be a full path, or a path relative to ContentRoot
  "FileExclusion" "*.pdb"
}

Launching Node App on EC2 Instance
From within steam-deploy-public launch the Node app using pm2 (a process management tool) so it will restart automatically if there is a crash or abnormal exit: pm2 start app.js

You can stop the app using: pm2 stop app.js

Show status of pm2 processes: pm2 list

If pm2 isn’t installed, install with:  npm install pm2 -g

For additional information on pm2 see: http://pm2.keymetrics.io/docs/usage/quick-start/

To ensure the Node app stays running when you close the session you can use the screen command:

Type screen then launch the app with pm2
Press Ctrl+A then Ctrl+D to detach your screen. You can logout or close the session and the process will continue to run.
To resume after logging back in type screen -r
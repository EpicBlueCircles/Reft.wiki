# Step 1:
Clone the repository to your local directory

# Step 2:
In Eclipse, go to import>gradle. Follow the gradle import wizard and select the this repository's directory, the one that contains the folders "core", "html", "desktop", "gradle", and some other files and folders.

# Step 3:
You should now see 4 different projects in eclipse: "Reft", "reft-core", "reft-desktop", and "reft-html". In the -desktop project, go to `src.com.us.reft.desktop` and right click on DesktopLauncher, "select run as>run configurations...". In the Arguments tab, select 'other' for the Working directory, and put in `${workspace_loc:reft-core}` then click apply.

# Step 4:
Right-click on the "reft-core" project in eclipse. Go to "Build Path>Add External Archives..." and navigate to the directory of "Reft", then click on the "json-simple-1.1.1.zip" file in the dependencies folder.

1. Add MagicalRecord as a git submodule
 * cd basefolder   <where .git is>
 * git submodule add https://github.com/magicalpanda/MagicalRecord.git myApp/vendor/MagicalRecord
 * git commit -m "Adding MagicalRecord submodule"

2. Add MagicalRecord to the App in Xcode
 * File -> Add files to "myApp"...
 * Navigate to myApp/vendor/MagicalRecord/MagicalRecord
 * Uncheck "Copy items into destination group's folder"

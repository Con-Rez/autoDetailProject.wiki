# How to change images on the gallery page

This guide will provide steps for future developers to use to change the photos in the gallery.

## Table of Contents
- [Login to Admin portal] (#Admin-Portal-Login)
- [Editing Photos] (#Edit-Photos)
- [Adding New Photos to Database] (#Adding-Photos)

## Admin Portal Login
1. Visit Admin access here: http://127.0.0.1:8000/admin
2. Enter "akadmin" for Admin user
3. Enter "Carmaker8DivisiveCinema" for admin password

## Edit Photos
1. Go to the photos link on the Admin page
2. You should see a button to choose a new photo. Click that and choose a new photo from your device.
3. Hit save. The photo may not have appeared to changed, if so press CTRL + F5 for a refresh. It should now appear.
4. This edit will save your new photo into the path where to old photo was. So if you want to keep the old photo, please create a backup.

## Adding Photos
1. The functionality to add photos directly from the admin portal is disabled to prevent any errors or bugs with the website. You will have to add them manually to the database.
2. The database is a db.sqlite3 file. In VSCode you can use this extension https://marketplace.visualstudio.com/items?itemName=yy0931.vscode-sqlite3-editor to directly edit the database in the IDE.
3. Once you have the extension installed. Find the table named "home_photo". There you will find the database of images with their descriptions, a custom name, and their relative directory using its filename.
4. To add a new photo, fill out the relevant fields and make sure the photo is saved to the correct directory you have it point to or and error might appear. 
5. Press Commit and the database should be updated with the new photo. You can check the Admin Portal to see if it was successful.
6. This feature only adds a new photo. If you want to use that photo, you will have to write code for that otherwise any newly uploaded photos will be in the database but will not be used or seen on the website.
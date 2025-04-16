# How to change images on the gallery page

This guide will provide steps for future developers to use to change the photos in the gallery.

## Table of Contents
- [Login to Admin portal](#Admin-Portal-Login)
- [Editing Photos](#Edit-Photos)
- [Adding New Photos to Database](#Adding-Photos)
- [Editing Videos](#Edit-Videos)

## Admin Portal Login
**1.** Visit Admin access here: http://127.0.0.1:8000/admin  
<img src="https://github.com/user-attachments/assets/9c7ac5df-d363-45d4-8342-94fd80408bed" width="400" height="75"/>

**2.** Enter "akadmin" for Admin user  
**3.** Enter "Carmaker8DivisiveCinema" for admin password  
<img src="https://github.com/user-attachments/assets/72b3ebc5-cf0a-4bcf-ad00-a633fba0999b" width="700" height="400"/>
 
## Edit Photos
**1.** Go to the photos link on the Admin page  
**2.** You should see a button to choose a new photo. Click that and choose a new photo from your device.  
<img src="https://github.com/user-attachments/assets/a8474ffe-30d1-4d15-b5cf-8cff9539b117" width="800" height="400"/>

**3.** Hit save. The photo may not have appeared to change. If so, press **CTRL + F5** for a refresh. It should now appear.  
<img src="https://github.com/user-attachments/assets/c79e4550-af40-47b8-a291-9fe03c85d956" width="800" height="400"/>

**4.** This edit will save your new photo into the path where the old photo was. If you want to keep the old photo, please create a backup.

## Adding Photos

**1.** The functionality to add photos directly from the admin portal is disabled to prevent any errors or bugs.  
**2.** The database is a **db.sqlite3** file. In **VSCode**, you can use this extension:  
   [VSCode SQLite3 Editor](https://marketplace.visualstudio.com/items?itemName=yy0931.vscode-sqlite3-editor)  
   to directly edit the database in the IDE.
**3.** Once you have the extension installed, find the table named **"home_photo"**. There you will find the database of images with their descriptions, a custom name, and their relative directory using its filename.  
<img src="https://github.com/user-attachments/assets/f2204bd1-6c9b-48cd-93eb-7333951d5141" width="800" height="500"/>

**4.** To add a new photo, fill out the relevant fields and make sure the photo is saved to the correct directory you have it point to, or an error might appear.  
**5.** Press **Commit**, and the database should be updated with the new photo. You can check the **Admin Portal** to see if it was successful.  
<img src="https://github.com/user-attachments/assets/77459794-daf6-4555-9cde-25e3e8c206cd" width="800" height="400"/>

**6.** This feature only adds a new photo. If you want to use that photo, you will have to write code for that. Otherwise, any newly uploaded photos will be in the database but will not be used or seen on the website.

# Edit Videos

**1.** Log into Admin portal
<img src="https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/adminPanelHome.png" width="900" height="275"/>
**2.** Click on the Transformation Videos Link
<img src="https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/adminPanelVideos.png" width="900" height="350"/>
**3.** Click on any Video you want to edit
<img src="https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/adminPanelVideosEdit.png" width="900" height="400"/>
**4.** Choose a file you would like to upload (Landscape videos is the best looking orientation)
<br>
**5.** Hit Save to apply changes to the videos on the site

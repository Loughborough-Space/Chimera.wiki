# Commands & Procedures

Hi! I'm your first Markdown file in **StackEdit**. If you want to learn about StackEdit, you can read me. If you want to play with Markdown, you can edit me. Once you have finished with me, you can create new files by opening the **file explorer** on the left corner of the navigation bar.


# List of Commands

 
|NAME|COMMAND TEXT|PROCEDURE|
|--|--|--|
|Arm|C-ARM|[View](#Arm)|
|Fire|C-FIRE|[View](#Fire)|
|Emergency Stop|C-ESTOP|[View](#Emergency-Stop)|


# Procedures

Synchronization is one of the biggest features of StackEdit. It enables you to synchronize any file in your workspace with other files stored in your **Google Drive**, your **Dropbox** and your **GitHub** accounts. This allows you to keep writing on other devices, collaborate with people you share the file with, integrate easily into your workflow... The synchronization mechanism takes place every minute in the background, downloading, merging, and uploading file modifications.

There are two types of synchronization and they can complement each other:

- The workspace synchronization will sync all your files, folders and settings automatically. This will allow you to fetch your workspace on any other device.
	> To start syncing your workspace, just sign in with Google in the menu.

- The file synchronization will keep one file of the workspace synced with one or multiple files in **Google Drive**, **Dropbox** or **GitHub**.
	> Before starting to sync files, you must link an account in the **Synchronize** sub-menu.

## Arm

You can open a file from **Google Drive**, **Dropbox** or **GitHub** by opening the **Synchronize** sub-menu and clicking **Open from**. Once opened in the workspace, any modification in the file will be automatically synced.


```mermaid
graph LR
A(Receive C-ARM)  --> B(Open Solenoid)
```

## Fire

You can save any file of the workspace to **Google Drive**, **Dropbox** or **GitHub** by opening the **Synchronize** sub-menu and clicking **Save on**. Even if a file in the workspace is already synced, you can save it to another location. StackEdit can sync one file with multiple locations and accounts.

```mermaid
graph TB
A(Receive C-FIRE)  --> B(OPEN Stepper Motor to x1 Degrees)
B -- Wait for t1 seconds --> C(Turn ON Igniter)
C -- Wait for t2 seconds --> D(OPEN Stepper Motor to x2 Degrees)
D -- Wait for t3 seconds --> E(Turn OFF Igniter)
E --> F(CLOSE Solenoid)
F --> G(CLOSE Stepper Motor)
```

## Emergency Stop

Once your file is linked to a synchronized location, StackEdit will periodically synchronize it by downloading/uploading any modification. A merge will be performed if necessary and conflicts will be resolved.

If you just have modified your file and you want to force syncing, click the **Synchronize now** button in the navigation bar
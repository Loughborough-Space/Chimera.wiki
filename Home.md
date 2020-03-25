# Commands & Procedures

Hi! I'm your first Markdown file in **StackEdit**. If you want to learn about StackEdit, you can read me. If you want to play with Markdown, you can edit me. Once you have finished with me, you can create new files by opening the **file explorer** on the left corner of the navigation bar.


# List of Commands

 
|NAME|COMMAND TEXT|PROCEDURE|
|--|--|--|
|Arm|C-ARM|[View](#Arm)|
|Fire|C-FIRE|[View](#Fire)|
|Emergency Stop|C-ESTOP|[View](#Emergency-Stop)|


# Procedures

## Command Text Definitions

The launchpad code contains definitions for each command, allowing for the command text to be easily modified, without having to individually update each reference in the code.

> _Launchpad.ino_
```ino
// Command codes
#define ARM "ARM"
#define FIRE "FIRE"
#define ESTOP "ESTOP"
```

Synchronization is one of the biggest features of StackEdit. It enables you to synchronize any file in your workspace with other files stored in your **Google Drive**, your **Dropbox** and your **GitHub** accounts. This allows you to keep writing on other devices, collaborate with people you share the file with, integrate easily into your workflow... The synchronization mechanism takes place every minute in the background, downloading, merging, and uploading file modifications.

There are two types of synchronization and they can complement each other:

- The workspace synchronization will sync all your files, folders and settings automatically. This will allow you to fetch your workspace on any other device.
	> To start syncing your workspace, just sign in with Google in the menu.

- The file synchronization will keep one file of the workspace synced with one or multiple files in **Google Drive**, **Dropbox** or **GitHub**.
	> Before starting to sync files, you must link an account in the **Synchronize** sub-menu.

## Arm

You can open a file from **Google Drive**, **Dropbox** or **GitHub** by opening the **Synchronize** sub-menu and clicking **Open from**. Once opened in the workspace, any modification in the file will be automatically synced.

![Arm Procedure Flowchart](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVEJcbkEoUmVjZWl2ZSBDLUFSTSkgIC0tPiBCKE9wZW4gU29sZW5vaWQpIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

## Fire

You can save any file of the workspace to **Google Drive**, **Dropbox** or **GitHub** by opening the **Synchronize** sub-menu and clicking **Save on**. Even if a file in the workspace is already synced, you can save it to another location. StackEdit can sync one file with multiple locations and accounts.

![Fire Procedure Flowchart](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVEJcbkEoUmVjZWl2ZSBDLUZJUkUpICAtLT4gQihPUEVOIFN0ZXBwZXIgTW90b3IgdG8geDEgRGVncmVlcylcbkIgLS0gV2FpdCBmb3IgdDEgc2Vjb25kcyAtLT4gQyhUdXJuIE9OIElnbml0ZXIpXG5DIC0tIFdhaXQgZm9yIHQyIHNlY29uZHMgLS0-IEQoT1BFTiBTdGVwcGVyIE1vdG9yIHRvIHgyIERlZ3JlZXMpXG5EIC0tIFdhaXQgZm9yIHQzIHNlY29uZHMgLS0-IEUoVHVybiBPRkYgSWduaXRlcilcbkUgLS0-IEYoQ0xPU0UgU29sZW5vaWQpXG5GIC0tPiBHKENMT1NFIFN0ZXBwZXIgTW90b3IpIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

## Emergency Stop

Once your file is linked to a synchronized location, StackEdit will periodically synchronize it by downloading/uploading any modification. A merge will be performed if necessary and conflicts will be resolved.

If you just have modified your file and you want to force syncing, click the **Synchronize now** button in the navigation bar

![Emergency Stop Procedure Flowchart](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVEJcbkEoUmVjZWl2ZSBDLUVTVE9QKSAgLS0-IEIoQ0xPU0UgU29sZW5vaWQpXG5CIC0tPiBDKENMT1NFIFN0ZXBwZXIgTW90b3IpXG5DIC0tPiBEKFR1cm4gT0ZGIElnbml0ZXIpIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)
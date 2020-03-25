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

## Arm

The arm command is the first that must be actioned in the fire sequence, as it opens the solenoid to allow oxygen flow from the storage tank to the combustion chamber.

![Arm Procedure Flowchart](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVEJcbkEoUmVjZWl2ZSBDLUFSTSkgIC0tPiBCKE9wZW4gU29sZW5vaWQpIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

## Fire

The fire command is the command that actually initiates the firing of the rocket engine.
**This command will only be sent by houston if the arm command has previously been sent!**

<table>
<tr>
<td><b>STAGE</b></td>
<td><b>ACTION</b></td>
<td><b>DESCRIPTION</b></td>
<td><b>IMPLEMENTATION</b></td>
</tr>
<tr>
<td rowspan="2">Pre Burn</td>
<td>OPEN Stepper Motor to x<sub>1</sub> Degrees</td>
<td>This will open the stepper motor to a specified degree. <br><i>E.g. x<sub>1</sub> = 45</i></td>
<td>
   <pre lang="ino">
   turn_right_degrees(45);
   </pre>
</td>
</tr>
<tr>
<td>Wait for t<sub>1</sub> Seconds</td>
<td>Wait for the specified amount of seconds <br><i>E.g. t<sub>1</sub> = 4</i></td>
<td>
   <pre lang="ino">
   delay(4000);
   </pre>
</td>
</tr>
<tr>
<td rowspan="2">Main Burn</td>
<td>Turn ON Igniter</td>
<td>Set the igniter pin to LOW, which will activate the igniter.</td>
<td>
   <pre lang="ino">
   digitalWrite(igniter, LOW);
   </pre>
</td>
</tr>
<tr>
<td>OPEN Stepper Motor to x<sub>1</sub> Degrees</td>
<td>This will open the stepper motor to a specified degree. <br><i>E.g. x<sub>1</sub> = 45</i></td>
<td>
   <pre lang="ino">
   turn_right_degrees(45);
   </pre>
</td>
</tr>
</table>

![Fire Procedure Flowchart](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVEJcbkEoUmVjZWl2ZSBDLUZJUkUpICAtLT4gQihPUEVOIFN0ZXBwZXIgTW90b3IgdG8geDEgRGVncmVlcylcbkIgLS0gV2FpdCBmb3IgdDEgc2Vjb25kcyAtLT4gQyhUdXJuIE9OIElnbml0ZXIpXG5DIC0tIFdhaXQgZm9yIHQyIHNlY29uZHMgLS0-IEQoT1BFTiBTdGVwcGVyIE1vdG9yIHRvIHgyIERlZ3JlZXMpXG5EIC0tIFdhaXQgZm9yIHQzIHNlY29uZHMgLS0-IEUoVHVybiBPRkYgSWduaXRlcilcbkUgLS0-IEYoQ0xPU0UgU29sZW5vaWQpXG5GIC0tPiBHKENMT1NFIFN0ZXBwZXIgTW90b3IpIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

## Emergency Stop

Once your file is linked to a synchronized location, StackEdit will periodically synchronize it by downloading/uploading any modification. A merge will be performed if necessary and conflicts will be resolved.

If you just have modified your file and you want to force syncing, click the **Synchronize now** button in the navigation bar

![Emergency Stop Procedure Flowchart](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVEJcbkEoUmVjZWl2ZSBDLUVTVE9QKSAgLS0-IEIoQ0xPU0UgU29sZW5vaWQpXG5CIC0tPiBDKENMT1NFIFN0ZXBwZXIgTW90b3IpXG5DIC0tPiBEKFR1cm4gT0ZGIElnbml0ZXIpIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQifSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)
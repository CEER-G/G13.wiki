## 3.1 Establishing Function

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/diksh/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/diksh/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{color:black;
	text-align:center;
	border:.5pt solid black;
	background:#F4CCCC;
	mso-pattern:#F4CCCC none;
	white-space:normal;}
.xl64
	{color:black;
	font-weight:700;
	text-align:center;
	border:.5pt solid black;
	background:#F4CCCC;
	mso-pattern:#F4CCCC none;
	white-space:normal;}
.xl65
	{color:black;
	text-align:center;
	border:.5pt solid black;
	background:#F4CCCC;
	mso-pattern:#F4CCCC none;}
.xl66
	{color:black;
	border:.5pt solid black;
	background:#FFF2CC;
	mso-pattern:#FFF2CC none;}
.xl67
	{color:black;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid black;
	background:#FFF2CC;
	mso-pattern:#FFF2CC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">



S.no | Functions from   User Perspective | Functions from   Designer perspective
-- | -- | --
1 | Easy to use | User friendly design
2 | Adjustable dispensing | Dispensing chalk by   mechanism
3 | Sense the chalk | Senses by IR sensor
4 | It should work for 8   to 10 times | Durability
5 | Special features | Easy to refill with   chalk
6 | Indication | Indication on LED
7 | It should store the   chalks properly | It should store 50   chalks

## 3.2 Function tree
<img src="https://github.com/CEER-G/G13/blob/main/Screenshot%20(1).jpg" height=600px width=1300/>

## 3.3 Function Clustering
<img src="https://github.com/CEER-G/G13/blob/main/Screenshot%20(2).jpg" height=600px width=1300/>

## 3.4 Subsystems Identified:

|SL|Subsystem|
|---|-----|
|1|Capture unit|
|2|Handling unit|
|3|Sorting unit|
|4|Interface unit|

## 2.5 Establishing Means- Morphological Chart
|Sno|Sub-Functions|Means 1|Means 2|Means 3|Means 4|
|---|-------------|-------|-------|-------|-------|
|1.|Sensing the coin|<img src="https://github.com/CEER-G/G3/blob/main/infrared.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/proximity.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/ultrasonic%20sensor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/photoelectric%20sensor.jpg" height=100px width=100px/>|
|   |               |Inrared Sensor|Proximity Sensor|Ultrasonic Sensor|Photoelectric Sensor
|2.|Pen movement|<img src="https://github.com/CEER-G/G3/blob/main/conveyoe%20belt.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/roller%20belt.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/pneumatic%20conveyor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/chute%20conveyor.jpg" height=100px width=100px/>|
|    |              |Conveyor Belt|Roller Belt|Pneumatic Conveyor|Chute Conveyor|
|3.|Dispenser|<img src="https://github.com/CEER-G/G3/blob/main/servo%20m.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/dc.jpg" height=100px width =100px/>|<img src="https://github.com/CEER-G/G3/blob/main/stepper%20motor.jpg" height=100px width=100px/>|
|    |              |Servo|DC motor|Stepper motor|        |
|4.|Power Source|<img src="https://github.com/CEER-G/G3/blob/main/adaptor.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/battery.jpg" height=100px width=100px/>|
|   |            |Adaptor |Battery|    |      |
|5.|Process Completion|<img src="https://github.com/CEER-G/G3/blob/main/lcd.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/led.jpg" height=100px width=100px/>|<img srx="https://github.com/CEER-G/G3/blob/main/buzzer.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/Speaker.jpg" height=100px width=100px/>|
|     |       |LCD Display|LED Display|Buzzer|Speaker|
|6.|Storing the pens|<img src="https://github.com/CEER-G/G3/blob/main/acrylic.jpg" height=100px width=100px/>|<img src="https://github.com/CEER-G/G3/blob/main/foam.jpg" height=100px width=100px/>|
|     |       |Acrylic|Foam|      |     |

## 2.6 Pugh Chart
|Design Objectives|Weights|Abhishek|Chandni|Swayam|Sachin|
|-----------------|-------|--------|-------|------|------|
|Safety|9|Datum|-|+|++|
|Ease of use|6|Datum|+|+|++|
|Portability|5|Datum|+|-|++|
Use of standard parts|7|Datum|--|+|-|
|cost|5|Datum|+|+|+|
|Score(+)|    |   |16|27|45|
|Score(-)|   |   |-23|-5|-7|
|Total|32|0|-7|22|38|

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:italic;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	border:.5pt solid black;
	white-space:normal;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:left;
	border:.5pt solid black;
	white-space:normal;}
.xl67
	{color:black;
	text-align:left;
	vertical-align:top;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	white-space:normal;}
.xl69
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;}
.xl70
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;}
.xl71
	{font-size:14.0pt;
	font-weight:700;
	text-align:center;
	background:#CCCCCC;
	mso-pattern:#CCCCCC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:italic;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	border:.5pt solid black;
	white-space:normal;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:left;
	border:.5pt solid black;
	white-space:normal;}
.xl67
	{color:black;
	text-align:left;
	vertical-align:top;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	white-space:normal;}
.xl69
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;}
.xl70
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;}
.xl71
	{font-size:14.0pt;
	font-weight:700;
	text-align:center;
	background:#CCCCCC;
	mso-pattern:#CCCCCC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_2196/AC/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-style:italic;
	text-decoration:none;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	border:.5pt solid black;
	white-space:normal;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:left;
	border:.5pt solid black;
	white-space:normal;}
.xl67
	{color:black;
	text-align:left;
	vertical-align:top;
	border:.5pt solid black;
	white-space:normal;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	font-family:"\0022Times New Roman\0022";
	mso-generic-font-family:auto;
	mso-font-charset:134;
	text-align:center;
	vertical-align:middle;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;
	white-space:normal;}
.xl69
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:none;
	border-left:.5pt solid black;}
.xl70
	{color:windowtext;
	border-top:none;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;}
.xl71
	{font-size:14.0pt;
	font-weight:700;
	text-align:center;
	background:#CCCCCC;
	mso-pattern:#CCCCCC none;}
-->

</head>

<body link="#1155CC" vlink="#1155CC">

## 2.7 Justification for the score given
|Design no|Objective|Score Allocated|Justification for the score|
|---------|---------|---------------|---------------------------|
|1|Safety|0|Datum|
|  |Ease of use|0|Datum|
|  |Portability|0|Datum|
|   |Use of standard parts|0|Datum|
|   |Cost|0|Datum|
|  |   |   |  |
|2| Safety|-9|Due to improper design|
|  |Ease of use|6|Wants more modification|
|  |Portability|5|Due to heavy weight|
|   |Use of standard parts|-7|Not aware of components|
|   |cost|5|Cost is fixed i.e.3500|
|  |   |   |   |
|3|Safety|9|Proper design|
|  |Ease of use|6|Light weighted components are used|
|   |Portability|-5|Some of the components are not portable|
|   |Use of standard parts|7|Aware of components|
|   |Cost|5|cost is fixed i.e.3500|
|  |   |   |  |
|4|Safety|18|Proper design with proper concept|
|  |Ease of use|12|Modified and light weighted components|
|   |Portability|10|Light weighted components|
|   |Use of standard parts|-7|Aware about components|
|  |Cost|5|cost is fixed i.e. 3500|
 


## 2.8 Subsystem List
|Sl.No|Subsystem List|
|-----|--------------|
|1|Storing Unit|
|2|Interface Unit|
|3|Sensing Unit|
|4|Dispensing Unit|

## 2.9 Interaction Details

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/abhis/AppData/Local/Packages/oice_16_974fa576_32c1d314_353b/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font5
	{color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font6
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;}
.font7
	{color:black;
	font-size:10.0pt;
	font-weight:700;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;}
.xl66
	{color:red;
	font-size:11.0pt;
	font-weight:700;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl67
	{color:black;
	font-weight:700;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl68
	{color:black;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl69
	{color:black;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl70
	{color:black;
	font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid black;
	background:#EFEFEF;
	mso-pattern:#EFEFEF none;}
.xl71
	{color:windowtext;
	border-top:.5pt solid black;
	border-right:none;
	border-bottom:.5pt solid black;
	border-left:none;}
.xl72
	{color:windowtext;
	border-top:.5pt solid black;
	border-right:.5pt solid black;
	border-bottom:.5pt solid black;
	border-left:none;}
.xl73
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:.5pt solid black;
	border-right:none;
	border-bottom:.5pt solid black;
	border-left:.5pt solid black;
	background:#FFE599;
	mso-pattern:#FFE599 none;}
-->
</head>

<body link="#1155CC" vlink="#1155CC">



Activity 3- 15 mins |   |   |   |  
-- | -- | -- | -- | --
Activity 3  :   Interaction Details
  |   |   |   |   |  
Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 |   |  
Spatial |   | + |   |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  
  |   |   |   |   |  
Subsystem 2 | Subsystem 1 | Subsystem 2 | Subsystem 3 |   |  
Spatial |   |   | + |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  
Subsystem 3 | Subsystem 1 | Subsystem 3 | Subsystem 4 |   |  
Spatial |   | + |   |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  
Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3 |   |  
Spatial |   |   | + |   |  
Data | + | + | + |   |  
Material | + | + | + |   |  
  |   |   |   |   |  



</body>

</html>


</body>

</html>




# Title: Mannerzing<br>

## Demo Video
<object width="425" height="350">
  <param name="movie" value="http://www.youtube.com/user/wwwLoveWatercom?v=BTRN1YETpyg" />
  <param name="wmode" value="transparent" />
  <embed src="https://youtu.be/-MvGCo1ItgY"
         type="application/x-shockwave-flash"
         wmode="transparent" width="425" height="350" />
</object>

## Team members information :<br>
* 201233297 Donghan Kim latencysnake@gmail.com<br>
* 201635837 Shinjeong Lee mysjlove98@naver.com<br>
* 201735877 Eunseo Jeong esjeong153@naver.com<br>
* 201735881 Soyeong Cho thduddkrak@naver.com<br>

## Brief description : <br>
* Based on the embarrassing experience of ringing or alarm in public, We thought it would be nice if there was an application that automatically changed the mode when I forgot to change it to manner mode.<br>
* It is an application that automatically changes to Manner Mode when you access a user-specified time and place.<br>

## Contents : <br>

### Utility : <br>
When I did not expect it, an embarrassed event occurs<br>

1. The desired mode differed according to age youth mostly use silent mode, but the aged mostly use sound mode. we will implement a simple and kind UI that everyone can use simply.<br>

2. Users can set sounds or vibration settings for each application as needed. there is someone wants a mobile in a silent mode, but call or message is a sound mode. We may satisfy all of them.<br>

### Usability : <br>

Unlike other scheduled apps, you only need to set 'when' to avoid inconvenience.<br>

### Difference : <br>

<table border = "1" align = "center">
<tr align = "center">
<td colspan = "2"><b>Compare with a similar app (Mute by location)</b></td>
</tr>
<tr align = "center">
<td><b>Mute by location</b></td>
<td><b>Mannerzing</b></td>
</tr>
<tr align = "center">
<td>Complicated UI</td>
<td>Simple UI</td>
</tr>
<tr align = "center">
<td><i>Usability is poor</i> enter the schedule of the place in hours</td>
<td><i>Usablitiy is good</i> enter only the silent mode time zone.</td>
</tr>
<tr align = "center">
<td>Sound mode control by application is impossible</td>
<td>It is possible to set the vibration or silence mode for each application</td>
</tr>
</table>
<br>
<br>
<table border = "1" align = "center">
<tr align = "center">
<td colspan = "2"><b>Compare with a similar mode ("Not disturb mode" in android)</b></td>
</tr>
<tr align = "center">
<td><b>Not disturb mode</b></td>
<td><b>Mannerzing</b></td>
</tr>
<tr align = "center">
<td>No phone notifications at all, so user may miss call</td>
<td>Even in silent mode, call notifiaction goes to user (not by sound)</td>
</tr>
<tr align = "center">
<td>Sound mode control by application is impossible</td>
<td>It is possible to set the vibration or silence mode for each application</td>
</tr>
</table>

### Others : <br>

<b>Individual works :</b><br>
* Github Team webpage & Wiki page open: Donghan Kim<br>
* Create PPT file: Shinjeong Lee & Eunseo Jeong<br>
* Presentation: Soyeong Cho<br>

<b>Teamworks :</b><br>
* Brainstorming<br>
* Software design<br>
* Coding<br>

## Key features :<br>
* A function to automatically change into a manner mode and a silent mode when you enter a specified location.<br>
* There is no awkward situation caused by the sound of the mobile.<br>
* Battery efficiency<br>
&nbsp; 1. When the time is pre-registered in the app by user, the app requests the location information.<br>
&nbsp; 2. Requesting GPS location information and switching to vibration/silence mode if it matches the user's present location.<br>
&nbsp;&nbsp; 2-1. If the user has not yet arrived at the location, request GPS again when sending data for more than 10 minutes using a gyro sensor.<br>
&nbsp; 3. If the user is indoors and Wi-Fi is available, use it to request location information by replacing GPS.<br>

## Required technologies for implementation :<br>
* Google map Api<br>
* Motion sensor<br>
* GPS<br> 
* Wi-Fi location databases<br>
and maybe more..<br>

## Timeline :<br>
<b>Expected to any extent; may increase or decrease</b><br>

<table border="1" align = "center">
<tr align = "center">
<td><b>Date</b></td>
<td><b>Schedule</b></td>
</tr>
<tr align = "center">
<td>1st week (4/27 ~ 5/3)</td>
<td>App icon, splash screen, google map API</td>
</tr>
<tr align = "center">
<td>2nd week (5/4 ~ 5/10)</td>
<td>Main activity UI, screen switching for each button</td>
</tr>
<tr align = "center">
<td>3rd week (5/11 ~ 5/17)</td>
<td>UI of user's schedule input.</td>
</tr>
<tr align = "center">
<td>4th week (5/18 ~ 5/24)</td>
<td>Google drive 1 (build database)</td>
</tr>
<tr align = "center">
<td>5th week (5/25 ~ 5/31)</td>
<td>Mid Term exam</td>
</tr>
<tr align = "center">
<td>6th week (6/1 ~ 6/7)</td>
<td>Google drive 2, implementation function</td>
</tr>
<tr align = "center">
<td>7th - 8th week (6/8 ~ 6/21)</td>
<td>Merge function, Error improvement, debugging</td>
</tr>
<tr align = "center">
<td>9th week (6/22 ~ )</td>
<td>Design of UI</td>
</tr>
</table>
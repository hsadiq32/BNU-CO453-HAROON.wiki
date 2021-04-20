# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Class Diagram](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/use%20case.PNG)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/class%20diagram.PNG)
## Testing (18 marks)

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_32_44.png" style="max-width:250px">

_I designed the UI to look minimal and more usable therefore I got rid of the standard tables_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_33_00.png" style="max-width:250px">

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Capture.PNG" style="width:250px">

_Creating a Photo post is fast and easy with explorer file integration_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_35_20.png" style="max-width:250px">

_The finished product of creating the Photo Post is an adaptive HTML and CSS card which morphs to what content is shown as seen below_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/a1.PNG" style="max-width:250px">
<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/a2.PNG" style="max-width:250px">

_Creating a Message post is also frictionless with the multiline message and username_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_35_32.png" style="max-width:250px">

_All of these cards are then put together on the index page, ready for filtering and browsing_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_38_06.png" style="max-width:250px">

_When opening any post, more details are shown, such as the timestamp, likes, comment amount and comments.

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_38_40.png" style="max-width:250px">

_Adding a comment to a page is as simple as clicking the blue icon and typing out your comment_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_39_11.png" style="max-width:250px">

_All comments and likes show up in a presentable manner and work across messages and photo posts_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_39_24.png" style="max-width:250px">

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_40_56.png" style="max-width:250px">

_Deleting works as it should_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_53_16.png" style="max-width:250px">

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_53_27.png" style="max-width:250px">

_All filters work flawlessly_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_51_41.png" style="max-width:250px">

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_52_03.png" style="max-width:250px">

_*A-Z filter_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_38_06.png" style="max-width:250px">

_*Timestamp filter_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/Index%20-%20CO453_WebApps%20-%20Google%20Chrome%2020_04_2021%2006_52_15.png" style="max-width:250px">

_The cards are fully responsive allowing multiple cards to be shown on larger displays_

<img src="https://github.com/hsadiq32/BNU-CO453-HAROON/blob/master/Images/App04/scrnli_20_04_2021_06-50-54.png" style="max-width:250px">

### More images of all testing can be seen <a href="https://github.com/hsadiq32/BNU-CO453-HAROON/tree/master/Images/App04">here</a>

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. A limitation of this web app is only allowing one core function per page, for example, adding a message redirects the user to another page.
2. An improvement to the web app is to implement full file upload allowing the user to automatically view images without manually moving files.
3. Another improvement is to implement a file recognition system that would automatically detect which posts are being created, for example, if the user inputs an image and text the system will flag that as a photo post and create it due to key factors.
4. A limitation of this current application is because of the limited hardware available for a social media platform, meaning, currently the web app is running in localhost making the social media aspect of the app to be stunted by the environment it is in.
5. Due to the majority of social media consumed on mobiles, a great way to get this platform going is to produce apps tailored to that market, therefore using android studio and natively developing for android can increase the demographic and create a better experience for mobile users.
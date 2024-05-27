# Timesheet

## Week 1 (Project Setup)
- Davis Christianson
  - Sunday, April 21st 2024
    - 4:31pm - 8:36pm
  - Initial project setup meeting the requirements of having a GitHub repository, 10 starting issues, created a Milestone to follow and created a README including all the project members and project description.

## Week 2 (April 8th - 14th)
- Davis Christianson
  - Sunday, April 21st 2024
    - 10:20pm - 11:20pm
  - Monday, April 22nd 2024
    - 9:36am - 12:15pm
  - Time spent on relearning how to do pull requests, make sure my new classes that I created were in the correct spots. There was a possible solution I found where one could store the image in a property (link is commented in above mentioned property in the card class). Planning also done for the CRUD pages I'll add + database creation to test out making a card. Probably will need help on certain things about that. Also running into some issues with some auto generating files that are continuously changing causing some issues with GitHub pushing and pulling since they always appear with any coding change I do.

## Week 3 (April 15th - 21st)
- Davis Christianson
  - Sunday, April 21st 2024
    - 10:20pm - 11:20pm
  - Monday, April 22nd 2024
    - 9:36am - 12:15pm
  - Sunday, April 28th 2024
    - 5:45pm - 6:49pm 
  - Work was about going over how to create pages and have them function like a Create, Read, Update and Delete pages specifically for both my Account and Card class. Took a bit of researching and planning using a mix of referencing old projects and use of Bing copilot ai to specifically search on how to add those pages to my project. It was spent mostly researching and experimenting, couldn't quite get pages to work. I continued and was about working on finishing some issues and merging pull requests, lots of time wasted on gitignore changes/issues. I was finishing some issues I had started and planned to finish that day for my weekly submit but didn't get to till later and delete/fix gitignore related files.

## Week 4 (April 22nd - 28th)
- Davis Christianson
  - Sunday, April 28th 2024
    - 6:50pm - 7:50pm
  - Thursday, May 2nd 2024
    - 4:19pm - 5:18pm
  - Wednesday, May 22nd 2024
    - 4:25pm - 6:33pm
  - This weeks work was mostly focused on mostly creating views that will be used for CRUD functionality of the website and serve as a template/rough outline of what each and every view will be doing, CRUD functionality wise, for the class itself. This includes the account system and its relative registration, updating and deleting account structure and the card creation system with it's catalog, card creation, card deletion and updating of the accounts card. I believe I will have to do some editing for the websites themselves as perhaps the websites I added are not needed but for now I'll be seeing what needs to be changed/deleted/added as I go. Started on navigation between the websites and through adding navigation for the websites I should also end up completing the CRUD functionality for the websites around the same time too but I'll see when I get there.

## Week 5 (April 29th - May 5th)
- Davis Christianson
  - Wednesday, May 22nd 2024
    - 7:30pm - 10:35pm
  - Thursday, May 23rd 2024
    - 7:00am - 8:17am
  - This week was about finishing and applying navigation between all the websites. For now most navigation works as intended and have only run into slight issues when it comes to add CRUD functionality into the mix with the cards and such. Most of the navigation sits in the toolbar and can be clicked through without issue. A lot of fine tuning and a whole view replacement was needed as some stuff generated where I didn't want it to and other small issues that when auto generated did not match the names of my current views so those had to be fixed as well. After I manage to get CRUD functionality working, which is the main focus for now, I will start to get into filling out the website with more flavor and look and also work on storing an image and then displaying it with the stats for the card either nearby or laying on top of the image in a preset or customizable image. 

## Week 6 (May 6th - May 12th)
- Davis Christianson
  - Thursday, May 23rd 2024
    - 2:00pm - 6:10pm
  - Spent time working on navigation between the websites and then set up a one to many relationship in the database between the Account class and the Card class. Then I spent around 3 hours working on an error that appeared in the Account controller that didn't allow me to pass in an account from the database into the controller methods to allow me to use CRUD functionality and such on the account currently logged in. It was really difficult and frustrating to deal with as I spent a lot of time debugging and testing out ways to get it to work but I didn't have any success. This ended up adding some more time then I initially intended so part of it breached over into Week 7 but I did get some help from my teacher so I hope to implement those tips I got into a working solution.

## Week 7 (May 13th - May 19th)
- Davis Christianson
  - Thursday, May 23rd 2024
    - 6:12pm - 7:10pm
  - Friday, May 24th 2024
    - 5:16pm - 8:20pm
  - I did spent another part of around 1-2 hours trying to get the user id received by the methods and I eventually figured out a way that included searching up the Account object with the associated email in two specific methods which were the CreateAccount and LoginAccount that would then use the email from the loginViewModel created during the login process. I was then able to grab the UserId as an integer and send it in the private method LogUserIn which set the Email and Id values. These then were obtained using a HttpContext.Session.GetInt32 to obtain the session id which would be the correct AccountId associated with the same Account object the email was associated with. Since the AccountId was now obtained the DeleteAccount and UpdateAccount pages loaded with their previous code still in place since it wasn't getting a null value for the input int id in their methods. Afterwards it was just about cleaning up the code and testing everything before I merged the completed code into main. Afterwards I merged the completed code into the branch I had that was focused on CRUD functionality for the Card class.

## Week 8 (May 20th - May 26th)
- Davis Christianson
  - Sunday May 26th, 2024
    - 2:00pm - 4:45pm
    - 10:15pm - 11:30pm
  - This week was kind of disappointing for me since I really struggled to get this Card Class working with full CRUD functionality and it has been tough trying to find solutions to the issues I have been dealing with. Part of it was getting the one to many relationship which is causing me a decent amount of issues but it definitely is something I need to have for the type of website I have. Basically it makes it hard for the Model.State to validate my model since the form submitted info is the only that counts towards it even if I supplement other info such as the Account object for the linking of the card to that specific object. Which I spent a decent time on figuring out how to get around that by trying out various Model methods and eventually figured it out. Of course I ran into another issue where the database which is auto generated makes an additional foreign key column when I don't have that property and still does it even after I direct it to the property I want to be a foreign key so I'll have to keep troubleshooting and see if I can get it to work.

## Week 9 (May 27th - June 3rd)
- Davis Christianson
  - 

## Week 10 (June 4th - June 12th) FINAL WEEK
- Davis Christianson
  - 
Davis Christianson
- Week 1
    - Just setup for the quarter, nothing to submit this week

- Week 2
    - This week I spent a lot of time researching and experimenting with different API's to use and I wasn't sure what kind of API or if the way an API is integrated would count towards the rubric requirement of an API integration. However I did find some to possibly use in the future so I have some options available and currently I am working towards integrating SendGrid as a Web API for my website. It was giving issues at first so I decided to come back to it later but then I found some videos on using the SendGrid API so currently I am working on those right now. I will see if there is any testing or issues I need to buffer out but I'll see come this last video I am following along with. 

- Week 3
    - This week was spent finishing up the SendGrid API and thankfully it was working as intended. The next hard part comes along where I realized I needed to add some sort of ASP.NET Identity or something similar to function as a way to properly use the SendGrid API. Doesn't really make sense to only send an email based upon loading the website rather than for changing a password or account verification. I also started working on other issues as way to take a break from the SendGrid API, which was fixing some issues such as documentation and fixing unintended feature with accounts and their respective cards. Made it so only the cards associated/created by the account get shown in the index list after logged in rather than all of them. Something I started working on was Azure Blob Storage and that is taking quite a bit of time with researching and getting all the necessary resources for.

- Week 4
    - Most of this time was spent troubleshooting and trying to figure out how to implement blob storage. While implementing blob storage hasn't been a problem yet the task of trying to get the URL from the form in the Create Card cshtml page has been a nightmare. It can't transfer over due to the property CardImage being a string value only, but it wouldn't necessarily be an issue if I was just able to get the image itself. Because I'm pretty sure once I get the image that was uploaded I can then send it over to azure blob storage, obtain an image url and then replace CardImage string value with the image url itself and then I always have the image related to the correct card for display. 

- Week 5
    - This week was spent working more on the Azure Blob storage and getting everything set up, the main issues I have been running into is the just the connection part now. Earlier when I was working it was kind of going through and setting up the Create Card view correctly and something that I had to do was create a CombinedModel and ImageModel(to hold the image uploaded by the user) which will contain both the CardModel and ImageModel and allow me to send both at the same time on click of the submit button. This should allow me to get the image without it going through the card model and only turning into a string value. Now the hard part comes from when I was setting up the azure blob connection and service, which was a new folder I created, to help aid the new code that should process the image and then add it to the blob storage while also getting the image url in the process where I can then add that to my Card Model. The part now is getting it to work since I'm getting some errors now just trying to load the page.

- Week 6
    - 

- Week 7
    - 
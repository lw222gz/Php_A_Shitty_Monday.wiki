Here is a list of test cases:

|Testcases|How to test|Status|
|----|-------|------|
|1-View posts|All the current posts in the database are shown to an inlogged user. Can be tested by viewing current data in the database and see if all posts are there.|Passed|
|2-Can create a post|A created post should show up on the main page when submitting it.|Passed|
|3-Posts images|If a post has a image that image should be just for that specific post. Test by uploading diffrent images to different posts.|Passed|
|4-Deleted|After a certain deadline(1 week) the post and it's data is deleted(text and image). Test by setting the deadline time in the code to 1-2 minutes to see if it works.|Passed|
|5-Verification test|Make sure that when an account has been verified the user CAN loggin, otherwise a message should show that their account is not yet verified.|Passed|
|6-Upvote test|A user can only upvote or downvote a post ONCE.|Not tested yet|

Here is a list of test reports be and their results.

|Test reports|Description|Status|Date of report|
|-----------|-----------|------|--------------|
|1-The awkward moment|So as I was finishing up for the day, just git commited and pushed, I was describing what you could do in my application to a friend, and as I came to the part of writing a post I realised that I forgot to stirp the text of HTML-tags, therefore you could literally write a script in the textarea that could wipe out the db or make the entire site crash. Luckily my friends left me some reminders for me by filling the post wall with style-tags to make it all pink and linking in images/ gifs of spiders and cats. Will be first thing I fix towmorrow.|Chaos|13/10-15|
|2(2)-Can Create a Post|A Post can successfully be created and it's added to the DB.|Passed|13/10-15|
|3-(UPDATE)The awkward moment|This is now fixed. I do the strip_tags on all given data.|Passed|14/10-15|
|4(4)-Deleted|Tested my delete query, and it works perfectly. Tested it by firstly setting so that it would delete any day old post, and then set a random post I've made to yesterdays date and then update the page so the function would run.|Passed|14/10-15|
|5-View Posts|All posts can be viewed, also I made it today so that when you register you have to give a display name, that being the name that is now being shown when you do a post. This has been tested successfully.|Passed|14/10-15|
|6(3)-Posts images|I've made it so if you upload an image with the name of an already existing image, that image gets a unique modifier. This has been tested successfully. Tho images does not get removed after 1 weeks time atm. This is next on my list.|Passed|22/10-15|
|7(4)- Deleted|Images now also get deleted when 1 week old. Or well technically they get deleted when there is no url to them in the DB.|Passed|23/10-15|
|8(5)-Verification Test|I have tested the verification function and it works, tho I had to paste the verification url manually into the webbrowser becuase cloud9 doesnt allow outgoing mails to be sent. I will be testing the email part aswell (hopefully) towmorrw on the live page.|Partially|24/10-15|
|9(5)-Verification Test|An email is successfully sent by the webhotel, abit slow but in the end it all works.|Passed|26/10-15|
|10(5)-Verification Test|Found out today that mail() works kinda shady on the freewebhosting, it doesnt allways send an email to a user. And since I do not have a re-send email function this could prove troublesome. Too late to do anything now.|Works at times|27/10-15|
|11(UPDATE)(3)-Posts images|I changed how the image naming works, it now gets a random md5(time()) name instead of the original name because I noticed a bugg when you uploaded a picture with a space in it's name.|Passed|27/10-15|
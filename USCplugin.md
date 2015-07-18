### History

A [team](https://github.com/AALLHackathon2015/USCplugin/wiki/Team) of law librarians during the [American Association for Law Libraries Hackathon](http://www.aallnet.org/conference/education/programs-and-workshops/workshops-and-conell/workshop-1.html) at  [Peirce College](https://www.peirce.edu/?cto=2981c6abd5934584&gclid=CP-I8v-B5cYCFZWRHwod6DME6w) in July 2015 considered some issues  which could be solved with a bit of code.

Elliot suggested a problem which he encountered when using Google Scholar. When a user pulls a case and the United State Code is cited, there is no indication if that law has been amended since the date of that case decision.

![Lucidore v. New York State Division of Parole](https://github.com/AALLHackathon2015/USCplugin/blob/master/USC%20example.png)

Karen surveyed the Google Scholar Supreme Court and Federal Court decisions. She gathered examples of cases where the U.S. Code has been cited. She collected the hyperlinks in a Google spreadsheet. 

Sean and Elliot worked on creating a Javascript command that would pull the case decision date and all the U.S. Code dates referenced in the opinion. 

That information would be sent to another server where Artie's python code would compare the dates, checking to see if the code was amended since the date of case decision.  If there was an amendment, a link would be generated of where that amendment was located at uscode.house.gov . 


If the code had indeed been amended, the Javascript command would generate colored link...with the location of the amended code at uscode.house.gov .



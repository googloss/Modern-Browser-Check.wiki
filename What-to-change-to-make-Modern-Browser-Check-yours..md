### This has been updated on 3/15/2023 for update 1.0.0. This may be outdated.
Here's everything you need to change to make Modern Browser Check yours. This guide is only for _check_modern.html_ so please look for a different guide for _check.html_. This guide also uses Modern Browser Check version 1.0.0, unedited release source code.
# Make Modern Browser Check Yours by updating company title names and error codes.
1. Head to Line 5 to change the <title> element.
2. Head to line 51 to change the text that displays under "Checking your browser"
3. Go to line 55 and change [COMPANYNAME]
4. Go to line 56 and change [ERRORCODE]
5. Go to line 58 and change [COMPANYNAME]
6. Go to line 59 and change [ERRORCODE]
7. Go to line 60 and change the href="" element to your redirect site
8. Go to line 61 and change the [NEXTSITE] to the site you are redirecting to
9. [optional] Go to line 68 and change the time (in ms)
* 9a.       }, 10000); = 10s
* 9b.       }, 20000); = 20s
* 9c.       }, 5000); = 5s
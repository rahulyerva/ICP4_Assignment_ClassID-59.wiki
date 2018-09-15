**ICP-4 - Assignment Class Id:- 59**

**Course:** Advanced Software Engineering

**Professor:** Yugyung Lee

**TA:** 
1.Ruthvic Punyamurtula
2.Bhargavi Nadendla
3.Sravanthi Gogadi

**Team Details:**
1.Rahul Reddy Yerva
2.Kavin Kumar
3.Murali Krishna
4.Rupesh Doddala

**Objective**: To Create an android application , which converts English text into Desired language and also to change the username and password of a user along with sign-out option in the end.

**Approach:** First , we need to create Key & Value pairs in order to append different languages and their codes respectively. Then a function is created which takes the input in text format and converts it to desired language. Then a drop-down is created to select the language for this , we use spinners and configure spinners adapters. Finally, a signout button is created on the translate page.

**Required Screenshots:**

Login Page Screenshot:

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/LoginPage.JPG)

Translate Page:

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/Translate_xml.JPG)

Output Pages (English-Telugu):

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/Hello_Telugu.JPG)

Output Pages (English - Urdu):

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/Hello_Urdu.JPG)




**Code Explanation:**

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/KeyValue_Pairs.JPG)

We used spinners class and configured spinners adapters for getting dropdown.

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/Adding_LanguageCode.JPG)

Here I have added source text and langcode in the getURL()

![](https://github.com/rahulyerva/ICP4_Assignment_ClassID-59/blob/master/Screenshots/Function.JPG)

Here we have defined a function which takes the input from the dropbox and gives the respective code of the language.

Team mate:- https://github.com/kaphc/CS5551_ASE_ICP/wiki/ICP-4

**Bonus Questions:-**

**1.)Differentiate –Linear, Framed, Relative & Constrained layouts**

Linear Layouts:- Here we align views one after one sequentially either horizontally or vertically.

Framed Layouts:- is a view frame to display an object.

Constrained Layout:- It is similar to framed layout, but differs in functionality amongst its child views.

**2.)Differentiate –implicit and explicit intent?**

Implicit intent:- this component is used when we want to communicate between different applications.

Explicit intent:- this component is used when we want to communicate activities in the same application.

**3.)Do the android apps have main() –Justify your answer in either  case**

There is no main function in android as we have in java and other programming languages, but we need to specify the main activity in the manifest module.If not the griddle will not know where to start the application.

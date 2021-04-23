### COVID-19 INFOCENTER WIKI
## Team and Title Details
__________________________________________________________________________________________________
## SWE20001 Development Project 1
Lab 2 Group 5 
<br>
Team Members
| Name        | Image           | Student ID         | Role  |
| ------------- |:-------------:|:-------------:| -----:|
| Alesandro Micheal Ferdinand |  [[/images/alesandro.jpg ]]           |101228984 | Team Leader |
| Ibrahim Ahmed |  [[/images/ibrahim.jpeg ]]           | 101232969 | Developer 1|
| Maxine Yang |  [[/images/Maxine.jpeg ]]           | 101220281 | Deputy Team Leader |
| Kim Hansol  |   [[/images/hansol.jpeg ]]          | 100083483 | Developer 2 |


## Overview of Covid-19 Infocenter website
__________________________________________________________________________________________________
## Project Title: Covid-19 Infocenter website
### Short Description of Errors identified (HTML)
* [X] Title of Homepage should be changed
* [X] Team Name (`L2-team09` --> `L2-team05`)
* [X] Linking each of the html pages (using hyperlinks)
* [X] Adjust the hovering feature (highlighting) of the navigation bar to highlight the correct menu page 

### General issues to be fixed (HTML and CSS)
* [X] Edit the code for each of the pages
* [X] Analyse the CSS code from the `bootstrap.css` file 
* [X] Identify which components in the `bootstrap.css` file (css style tags - e.g. .id and .class names) are used to style each of the pages.
* [X] Separate the contents in the navigation-bar, headers, and the footer to another page
* [X] More pages will be added on as project progresses
* [] More style tags will be added and removed to/from the bootstrap file and more css files will be created (if necessary)
* [] Change all bootstrap css style tags in `px` to `em`


## Website layout
### Functionality
* [] Use PHP (Hypertext Pre-processing) to call common contents (navigation-bar, headers, and footer) within all pages (Efficient coding practices)

### HTML code
### Section 1
```
<!DOCTYPE html>
<html class="theme-cyan cdc-page-type-content cdc-2020" lang="en-us">

<head>
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
	<meta charset="utf-8">
    
    <link rel="shortcut icon" href="favicon.ico">
    <link rel="stylesheet" href="home_files/bootstrap.css">
    <link rel="stylesheet" href="home_files/app.css">
       
	<title>Home | COVID-19 Info Center</title>
    <meta name="description" content="">
    <meta name="keywords" content="">	
</head>
```
* The title tag (line 12) should change according to the page opened by the user
* Add content to the meta-tag for description and keywords (line 13 and 14)

### Section 2
```
<div class="container-fluid site-title">
    <!-- <div class=""> -->
        <div class="container">
            <div class="row">
                <h3>L2-team09</h3>
            </div>
        </div>
    </div>
```
* Change `L2-team09` to `L2-team05`

### Section 3
```
<div id="cdc-meganav-wrapper">
        
        <div class="container" id="cdc-meganav-bar">
            
            <nav class="navbar navbar-expand-xl yamm">
            
                <ul class="nav navbar-nav nav-justified w-100">
                  
                    <li class="nav-item" id="menu_home">
                        <a class="nav-link active" href="home.html">
                            Home						</a>
                    </li>

                    <li class="nav-item" id="menu1">
                        <a class="nav-link" href="page1.html">
                            Menu 1						</a>
                    </li>

                    <li class="nav-item" id="menu2">
                        <a class="nav-link" href="page2.html">
                            Menu 2						</a>
                    </li>

                    <li class="nav-item" id="menu3">
                        <a class="nav-link" href="page3.html">
                            Menu 3						</a>
                    </li>

                    <li class="nav-item" id="menu4">
                        <a class="nav-link" href="page4.html">
                            Menu 4						</a>
                    </li>

                </ul>
            </nav>
        </div>
    </div>
```
* Navigation-bar highlight issue to be fixed
* Alesandro mentioned in Slack that the word "active" next to the class name "nav-link" (line 10) is the navigation-bar styling tag that highlights the navigation-bar
* As the word active is added to all navigation-bars, the remaining 3 menu pages will be linked as they are created.

### Section 4
```
<div class="syndicate">
                        <div class="row ">
                            <div class="col-md-12">
                                <div class="card border-0 rounded-0 mb-3">
                                    <div class="card-body bg-primary">
                                        <div class="row">
                                            <div class="d-none">
                                                <div class="text-center">
                                                    <img src="home_files/clipboard.png" alt="Clipboard with checkmarks" class="card-img-top img-fluid p-0 bg-primary card-img-orig d-none d-md-block rounded-0">
                                                </div>
                                            </div>
                                            <div class="col">
                                                <h3 class="card-title h3 mb-3 text-left">Main content heading</h3>
                                                <p>Paragraph 1...</p>
                                                <p>Paragraph 2...</p>
                                               
                                            </div>
                                            <div class="pl-md-0 col-md-3 d-none d-md-block">
                                                <div class="text-center">
                                                    <img src="home_files/clipboard.png" alt="Clipboard with checkmarks" class="card-img-top img-fluid p-0 bg-primary card-img-orig d-none d-md-block rounded-0">
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
```
* The team has collectively agreed the purpose of the multiple `<div>` tags is for sectioning purposes and for bootstrap-styling
* The image named `"home_files/clipboard.png"` doesn't appear for the code at Line 9 - only the one at Line 20 appears. Therefore Line 9 is redundant and will be removed.

### Section 5
```
<div class="row ">
                            <div class="col-md-12">
                                <div class="color-bar cyan half">
                                    <div></div>
                                    <div></div>
                                    <div></div>
                                </div>
                                <div class="card border-0 rounded-0 mb-3">
                                    <div class="card-body ">
                                        <h2 class="card-title h3 mb-3 text-left">Content 2</h2>
                                        <p>Some content with plain background...</p>
                                        <p>Some list content...</p>
                                        
                                        <ul>
                                            <li>list item 1</li>
                                            <li>list item 2</li>
                                        </ul>
                                    
                                    </div>
                                </div>
                            </div>
                        </div>
```
* The code from Line 10 `<h2 class="card-title h3 mb-3 text-left">Content 2</h2>` contains the bootstrap style tag `h3` instead of `h2`


## General Information about website
### Disclaimer
!!!This website is created mainly for educational and non-commercial use only. It is a partial fulfillment for completion of unit SWE20001 - Development Project 1 offered in Swinburne University of Technology, Sarawak Campus. The web-master and author(s) do not represent the business entity. The content of the pages of this website might be outdated or inaccurate, thus, the author(s) and web-master does not take any responsibility for incorrect information disseminated or cited from this website.!!!

### Covid-19
Coronaviruses are a class of respiratory viruses that are spread via animal-to-human, human-to-human, and animal-to-animal contact. The Covid-19 virus strand is suspected to have spread from a bat to an anteater (or vice-versa) which then mutated and of which either mammal's meat was consumed by a human.



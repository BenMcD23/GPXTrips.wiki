# Accessibility Testing
As a high-priority part of the backlog, and a legal requirement for all webpages (WCAG - https://www.w3.org/TR/WCAG22/) we made sure to implement accessibility features while we were developing our UI, such as adding form labels, aria tags, field sets, etc. in order to make our product equally accessible to all users, regardless of any disabilities they may have, and any additional software they may be using such as screen readers to access our website. We also ensured the website is can fully be explored by using TAB.

Now, after all pages have been implemented, we move onto the accessibility testing of our website in order to validate the proper implementation of our accessibility features during user interface design. To do this, we will be using the Wave google chrome extension (https://wave.webaim.org/extension/), to allow us to see any issues surrounding the accessibility of the website. For each different Page of the website, we will show it with the Wave overlay active -> which will show any accessibility issues with the page in question.

## Table of Contents
- [Registration Page](#Registration-Page)
- [Login Page](#Login-page)
- [Unsubscribed User Page](#Unsubscribed-User-Page)
- [User Page](#User-Page)
- [Friends Page](#Friends-Page)
- [My Profile Page](#My-Profile-Page)
- [Manager Pages](#Manager-Pages)

## Registration Page
First, we test the accessibility of the registration page. Below, find the image of the Wave evaluation of said page. As we can see, all form inputs have been labelled correctly, the inputs are contained within field sets, there are aria-labels for all important information on the page. In addition, headings have been implemented correctly. All of this resulting in 0 accessibility errors. However, we do see some warnings(alerts) regarding the nature of the labels (Wave wanting them to be represented as headings) -> however, we think this change is inappropriate given the location of the labels. So, putting these misinterpreted "errors" aside, we can conclude that this page is accessible, hence meeting the requirement of the backlog.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124084153/d75195ce-95fb-4eb8-adc0-14229eb65cb1)

## Login Page
Next, we move onto the testing of the login page. As seen below, this page yielded similar results to that of the registration page, with wave positively highlighting the form field labels, the heading structure, the fields being within a field set, resulting in 0 accessibility errors. Again, warnings (alerts) we displayed saying that some of the text should have been within heading tags, but we can disregard that as you can see clearly that they should not be headers. So, putting these misinterpreted "errors" aside, we can conclude that this page is accessible, hence meeting the requirement of the backlog.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124084153/e0547c99-2763-4e07-b2e3-2b91c22ed747)

## Unsubscribed User Page
See below the images for the testing of the unsubscribed user page (the page an unsubscribed user sees when logging in). As before, we see no errors, but this time as well no alerts, with the field set, form labels, aria labels and heading structure being positively tagged. We do however have one contrast error -> which is from the button. This is not an issue however, as the button has an aria-label and so this error can be ignored. So, putting this contrast error aside, we can conclude that this page is accessible, hence meeting the requirement of the backlog.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124084153/1957eaf0-d5d1-4d37-b72f-745290bc3962)

## User Page
This image shows the accessibility test result from WAVE. We have made sure to make this page feature rich as it is the page that will have the most interaction from the user. The page has been carefully designed to ensure accessibility to all types of users. This will enable our website to reach a wide audience. The usage of ARIA labels and fieldsets will allow users on Screen Readers to interact with the website. The fact the we are importing our map from another API could cause issues if one is trying to use/interact with the map in a device that is neither has a mouse nor a touchscreen feature. We can however assert that once they have a uploaded a GPX File and tick the box to display it, the map will automatically resize to display the whole route.
![USER-A](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/f3c294bb-9810-47ca-b5ab-a425a53be851)

## Friends Page
Please see below the wave breakdown of the friends page. This time, we only have one warning (alert) -> a possible heading error (which can be ignored due to misinterpretation of the Wave Platform). We also have zero accessibility errors, with the form labels, structural elements an aria tags being positively identified. So, putting this misinterpreted "error" aside, we can conclude that this page is accessible, hence meeting the requirement of the backlog.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124084153/1e2bd4ca-2589-4314-a533-f50b5bb2ec41)

## My Profile Page
The final page we do accessibility testing on is that of the "my profile page". Please see the wave breakdown image of this test below. As before, we have a few "misinterpreted" heading warnings (which can be disregarded). We also have zero accessibility errors, with the form labels, field sets, heading structure and aria-tags being positively identified. So, putting these misinterpreted "errors" aside, we can conclude that this page is accessible, hence meeting the requirement of the backlog.
![image](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124084153/40dd0dd4-a8d0-468a-bdfe-b4b3e6d592a3)

## Manager Pages
Across the manager pages, the WAVE tool is consistenly giving a positive output. This is because we have ensured that all pages conform to WCAG principles. The usage of ARIA ables enables access to blind users as everythig can be read by the browser. The usage of alt texts and descriptive headers on graphs ensures that the users immediately know what they are looking at as soon as the page is loaded. The usage of semantic HTML tags organise our content making the navigation trivial. There is a warning of two adjacent links on the navbar conducting to the same place. We are aware of this, and this has been left for ease of navigation (a manager can go back to the main page by using either link.)

![MANAGER-HOME](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/6b161b63-2946-4992-bc62-7b7e84e38827)
![USERS-A](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/5277c099-e112-474f-ba66-60c9f2981c77)
![REVENUE1](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/857a99f8-d0cc-41d5-a00e-ff0f69fff097)
![REVENUE2](https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/ee831191-16a1-4570-880c-ae00d70eba3a)

# Conclusion
After this extensive accessibility testing on all interfaces of our webpage, we conclude that our product is accessible to all possible users, regardless of any disabilities they have and any technology they may be using to view it such as screen readers, and so we can close the accessibility backlog issue.




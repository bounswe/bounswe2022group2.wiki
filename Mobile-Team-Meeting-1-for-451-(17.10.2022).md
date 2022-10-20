# Meeting \#1 

## Details
 
📅 **Date:**
17.10.2022

📍 *Location:* 
 CMPE BM5 Classroom

🕐 *Duration:* 15.00 - 16.00

📝 *Note Taker:* Bahrican Yeşil

👥  *Attendees:*   
- [x] Bahrican Yeşil
- [x] Egemen Atik
- [x] Onur Kömürcü
- [x] Ezgi Aysel Batı

## Agenda
1. Determining the managers (network, local, and so on) we need
2. Determining the necessity of multi-language feature and its implementation
3. Determining the necessity of multi-theme feature and its implementation
4. Determining the screens we are planning to code (except the network and navigation work) until the next week (26th of October)
5. Assigning the screens to people by considering the work amount needed for a specific screen
6. Example application code review

## Discussion
1. We went over our authentication requirements and discussed the screens we need to have in the app. We determined the following screens as needed until next week: signup, login, forgot password, and verify email and change password screens. We also divided these screens among the team members and only one person took the responsibility of 2 screens (since one of them is login and login is so similar to the signup screen). You can see the responsible people in the action items section.
2. We discussed the way we will implement in the change password process. We either request the old password inside the app or request an email verification to change the password. In the end, we determined to request an email verification and use the same screens and logic with the forgot password.
3. We analyzed some example of Flutter applications to understand what kind of thing we will develop and which methods we can use. We took the following decisions in the implementation part:
- using navigation 1.0
- using shared preferences package for local storage
- using dio for network requests
4. We discussed whether we should have multi-language and multi-theme features in the app from now on or should we have the base setup but not the implementation. In the end, we decided to build the app skeleton to allow easy implementation of multi-language and multi-theme features. However, we will not directly include these features from now on. We will implement at the end if we have enough time.
5. We discussed the managers we need for the app in general and the managers we should implement until next week. Our decision is to implement network, local, and navigation manager in general and we should implement navigation in this week since it is required for screen coding.

## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:--------|:-----------:|:---:|-- |
| 1 | Implement the navigation manager | Bahrican Yeşil | 21.10.2022@ [23:59] |[#356](https://github.com/bounswe/bounswe2022group2/issues/356)|
| 2 | Implement the login screen | Onur Kömürcü | 26.10.2022@ [23:59] |Link will be given|
| 3 | Implement the main function, base mvvm setup and the first app widget | Bahrican Yeşil | 21.10.2022@ [23:59] |[#350](https://github.com/bounswe/bounswe2022group2/issues/350)|
| 4 | Implement the forgot pasword screen | Ezgi Aysel Batı | 26.10.2022@ [23:59] |Link will be given|
| 5 | Implement the language and theme provider and multi-theme support base setup | Bahrican Yeşil | 22.10.2022@ [23:59] |[#357](https://github.com/bounswe/bounswe2022group2/issues/357)|
| 6 | Implement the verify email screen | Egemen Atik | 26.10.2022@ [23:59] |Link will be given|
| 7 | Implement the signup screen | Bahrican Yeşil | 24.10.2022@ [23:59] |[#358](https://github.com/bounswe/bounswe2022group2/issues/358)|
| 8 | Implement helper extensions for responsive design | Bahrican Yeşil | 22.10.2022@ [23:59] |[#350](https://github.com/bounswe/bounswe2022group2/issues/350)|
| 9 | Analyze the manager, providers, extensions, and other code sections to learn and adapt | Egemen Atik, Ezgi Aysel Batı, Onur Kömürcü | 24.10.2022@ [23:59] |Link will be given|
| 10 | Document the mobile team meeting notes - Week 1 | Bahrican Yeşil | 20.10.2022@ [23:59] |[#349](https://github.com/bounswe/bounswe2022group2/issues/349)|
| 11 | Implementation of the tests for sign up screen | Bahrican Yeşil | 26.10.2022@ [23:59] |[#359](https://github.com/bounswe/bounswe2022group2/issues/359)|
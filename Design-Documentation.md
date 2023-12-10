# Design Documentation
**Rev. 2023/10/08 ver 1.0 (By Songmin Lee)**   
Initial Creation.  

**Rev. 2023/11/05 ver 1.1 (By Donghyun Yun)**.      
Update Data Model.  
Remove comment and report feature.
Update System Architecture.  
Removed redundant data model specification.  
Update API & external library usage details.  

**Rev. 2023/11/09 ver 1.2 (By Jun-Young Lee)**.      
Edit five key user stories.    
Fully remove comments in frontend components.  
Delete settings feature.   

**Rev. 2023/11/19 ver 1.3 (By Jun-Young Lee)**.      
Modify urls for backend api. 

**Rev. 2023/12/03 ver 1.4 (By SeongJun Jo)**.          
update implementation details. 

**Rev. 2023/12/03 ver 1.5 (By Songmin Lee)**.      
update system architecture.    
update backend class diagrams.       

**Rev. 2023/12/05 ver 1.6 (By SeongJun Jo)**.   
update frontend class diagrams    
    
**Rev. 2023/12/06 ver 1.7 (By SeongJun Jo)**.   
minor update to frontend class diagrams 

**Rev. 2023/12/06 ver 1.8 (By Songmin Lee)**.   
minor update to system architecture   
minor modification to backend class diagrams   

**Rev. 2023/12/10 ver 1.9 (By SeongJun Jo)**.   
update frontend testing plan    

**Rev. 2023/12/10 ver 1.10 (By Donghyun Yun)**.
update backend testing plan

# Members

안유리, 윤동현, 이성민, 이준영, 조성준

# System Architecture

![Screenshot 2023-12-06 at 5 51 27 PM](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/e98c4968-1989-48cc-803c-515e1dab8b6a)

# Class Diagrams and Data Model

## Frontend Class Diagrams

![Class Diagram Frontend](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/114854099/831ca63c-57c0-409a-97fe-c8650ccb9725)

## Backend Class Diagrams

![Screenshot 2023-12-06 at 5 43 01 PM](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/151ca5c5-4a69-4a82-b545-c3551ec463a1)

![Screenshot 2023-12-03 at 10 59 57 PM](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/7e348936-5edd-4c6e-be49-748c17e5b697)

## Data Model

<img width="1136" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/121419152/fd74a4ec-968e-44bf-bce5-6f3840a4d658">


# Implementation Details: Frontend Components

### 1. Login (first page)

- Props
    - None
- States
    - `email`: Initially null.
    - `password`: Initially null.
- Details
    - This component displays a login form. It contains:
        - Email input
        - Password input
        - Find Password button
        - Signup button
        - Login button
    - On clicking Login button, `login()` is called.
    - On clicking Signup button, `navigate()` is called and the user is navigated to `signup type screen`.
    - On clicking forgotpassword button, `navigate()` is called and the user is redirected to `find password screen`.
- Algorithms
    - `onValueChage()`: Set user input of `email` and `password` as value.
    - `login(email, password)`: Send request `POST /api/signin` with JSON body; its `email` field is the argument `email`, and its `password` field is the argument `password`.

### 2. Signup

- Props
    - None
- States
    - `email`: Initially an empty string (`''`).
    - `code`: Initially an empty string (`''`).
    - `password`: Initially an empty string (`''`).
    - `passwordCheck`: Initially an empty string (`''`).
    - `nickname`: Initially an empty string (`''`).
    - `department`: Initially an empty string (`''`).
    - `class`: Initially an empty string (`''`).
    - `interest`: Initially an empty list of string (`[]`).
    - `agree`: Initially false.
- Details
    - This component is devided into several screens. Each screen displays a certain signup form. Each contains:
        - Email Verification Screen
            - Email input
            - Code Send button
            - Code input
            - Next button
        - Password Set Screen
            - Password input
            - PasswordCheck input
            - Next button
        - User Information Screen
            - Nickname input
            - Nickname Check button
            - Department input
            - Class input
            - Interest input
            - Next button
        - Terms and Policy Screen
            - Agree buttons
            - Signup button
        - Signup Complete Screen
            - Back to Login Screen button
    - On clicking Code Send button, `signupEmailVerify()` is called and verification code is sent to user's email.
    - On clicking Next button on each screen, `navigate()` is called and user is navigated to next screen.
    - On clicking Next button on email verification screen, `loginCodeVerify()` is called before `navigate()`, and verifiy that user's email is right SNU email.
    - On clicking Nickname Check button on User Information screen, `checkNickName()` is called and check there is no same nickname on server.
    - On clicking signup button, `signupRegister()` and `navigate()` is called, and the user is navigated to Signup Complete Screen.
    - On clicking Back to Login Screen button, `navigate()` and `popUpTo()` is called, the user is navigated to Login Screen and cannot go back to previous Signup process.
- Algorithms
    - `onValueChange()`: Set user input of `email`, `code`, `password`, `password check`, `nickname` as value.
    - `signupEmailVerify(email)`: Send request `POST /api/verify_snu_email` with JSON body; its `email` field is the argument `email`.
    - `loginCodeVerify(email, code)`: Send request `POST /api/verify_code` with JSON body; its `email` field is the argument `email` and its `code` field is the argument `code`.
    - `navigate()`: Navigate to next screen.
    - `popUpTo()`: Clear back stack before navigation.
    - `signupRegister(email, password, nickname, department, class, interest, role)`: Send request `POST /api/signup` with JSON body; its `email` field is the argument `email`, and its `password` field is the argument `password`, and so on with `nickname`, `department`, `class`, `interest`. The `role` is set to `User` by default(`Group` user's signup process is separated).

### 3. ResetPassword

- Props
    - None
- States
    - `email`: Initially an empty string (`''`).
    - `code`: Initially an empty string (`''`).
    - `password`: Initially an empty string (`''`).
    - `password check`: Initially an empty string (`''`).
- Details
    - This component is devided into several screens. Each screen displays a certain signup form. Each contains:
        - Email Verification Screen
            - Email input
            - Code Send button
            - Code input
            - Next button
        - Password Set Screen
            - Password input
            - PasswordCheck input
            - Chage Password button
        - Password Change Complete Screen
            - Back to Login Screen button
    - On clicking Code Send button, `findEmailVerify()` is called and verification code is sent to user's email.
    - On clicking Next button on each screen, `navigate()` is called and user is navigated to next screen.
    - On clicking Next button on email verification screen, `loginCodeVerify()` is called before `navigate()`, and verifiy that user's email is right SNU email.
    - On clicking Change Password button, `findChangePassword()` is called and the user's password is changed into new one.
    - On clicking Back to Login Screen button, `navigate()` and `popUpTo()` is called, the user is navigated to Login Screen and cannot go back to previous Signup process.
- Algorithms
    - `onValueChange()`: Set user input of `email`, `code`, `password`, `password check` as value.
    - `findEmailVerify(email)`: Send request `POST /api/find/verify_email` with JSON body; its `email` field is the argument `email`.
    - `loginCodeVerify(email, code)`: Send request `POST /api/verify_code` with JSON body; its `email` field is the argument `email` and its `code` field is the argument `code`.
    - `findChangePassword(email, newPassword, newPasswordAgain)`: Send request  `POST /api/find/change_password` with JSON body;  its `email` field is the argument `email` and its `newPassword` field is the argument `password` and its `newPasswordAgain` field is the argument `password check`.

### 4. Calendar

- Props
    - None
- States
    - `date` : The specific date like `2023년 05월 03일`. Initially an empty string `""`.
    - `datePick` : Initially an false.
- Details
    - This component shows the `yyyy년 MM월 dd일` and is initially focused on today. The user can change the date.
    - Clicking the calendar icon sets `datePick` to true
    - Clicking the Confirm Button calls `onClick()`
- Algorithms
    - `datePick` : If true, open the datepicker dialog of android device.
    - `onClick()` : Set the `date` value as selected date. In home screen, send request `GET /api/post/keyword/{keyword}/festival/{is_festival}/date/{date}/{date}` to get the event data. In board screen, update date value with ViewModel.

### 5. HomeEventList

- Props:
    - `eventItemList`: The list of the event which is to be displayed.
- States:
    - `showEventCardPopup`: Initially false.
    - `selectedEvent`: Initially null.
- Details:
    - Displays a list of events for a particular day with event details.
    - Allows users to click on an event to view its details.
    - Clicking on an event triggers `showEventCardPopup` to be true and `selectedEvent` to be that event clicked. The dialog showing `selectedEvent`'s information appears.
- Algorithms:
    - `getEventByDate(keyword, isFestival, date)`: Get a list of events for the specified date with `Get /api/post/keyword/{keyword}/festival/{is_festival}/date/{date}/{date}`. The `eventItemList` is set to the response. Initially, the `keyword` is an empty string `""`, `isFestival` is `0`, `date` is `{today}`.
    - `showEventCardPopup`: Set to true when a user clicks on an event. Triggers the dialog to be shown
    - `selectedEvent`: Set to the event clicked by user. Contains the event's information.

### 6. HomeEventDetail

- Props:
    - `selectedEvent`: The information the event to be displayed.
- States:
    - `showEventCardPopup`: Initially true.
- Details:
    - Displays detailed information about a single event, including its description(title, place, duration etc.).
- Algorithms:
    - Takes a props and displays it. If user clicks Close button, `showEventCardPopup` is set to false and the dialog showing this is closed.

### 7. RecommendEvent

- Props:
    - `userToken`: The token of the user whose recommendations are to be displayed.
- States:
    - `recommendationList`: Initially an empty array. Stores event list recommended for the user.
    - `showDialog`: Initially false.
- Details:
    - Dialog displays a list of recommended events for a given user.
    - If the user is a group user, the recommendation is not supported and the instruction text is shown.
- Algorithms:
    - `showDialog` is set to true if user clicks Recommended Event button. Then it triggers to show the dialog of recommendation and calls `getRecommendationList(userToken)`.
    - `getRecommendationList(userToken)`: Gets a list of recommended events for the specified user with `GET /api/post/recommend`. The response is stored in the `recommendationList`.

### 8. BoardEventList

- Props:
    - `boardList`: Initially an empty list `[]`. 
- States:
    - `keyword`: Initially an empty string `""`.
    - `filterModal`: Initially false.
    - `startDatePick`: Initially false.
    - `endDatePick`: Initially false.
    - `eventId`: Initally `0`.
    - `role`: Initially an empty string `""`. Set to "User" or "Group" when user logged in.
- Details:
    - Displays a list of events with each event's summary.
    - Provides a search bar to enter keyword.
    - Allows users to apply filters based on date and category.
    - If the user is a group user, a "Post Event" button is visible to allow group users to create events and be navigated to the Event Post Page.
    - Clicking on an event triggers `navigate()` and the user is navigated to the Event Detail Page.
- Algorithms:
    - `onValueChange()`: Set user input of `keyword` as value.
    - `filterModal`: Set to true if user clicks filter. User can apply filter with date and category.
    - `{start/end}DatePick`: Set to true if user clicks date pick button on the filter. If true, this triggers datePicker to be shown. User can select date for filtering.
    - `searchEvent(token, keyword, isFestival, startDate, endDate)`: If user clicks Enter Key in keyboard or Apply button on the filter, this function is triggered. Search events from server with `GET /api/post/keyword/{keyword}/festival/{is_festival}/date/{start_date}/{end_date}/`. The response is stored in `boardList` and displayed.
    - `role`: If the user is Group user, the `role` is set to `Group` and Event Post Button is shown. If the user clicks this, the user is navigated to the Event Post Screen.

### 9. EventDetail

- Props:
    - `eventId`: The ID of the event to be displayed in the detail view.
- States:
    - `eventDetails`: Initially null, to store the detailed information of the event.
    - `role`: Initially an empty string `""`. Set to "User" or "Group" when user logged in.
- Details:
    - Displays detailed information about the event.
    - Provides options to like and favorite the event.
    - The group user is not provided the above options.
- Algorithms:
    - `getBoardDetail(token, eventId)`: Get a detail information of the event with `GET /api/post/{post_id}`. The response is stored in `eventDetails` and displayed. With the user token, receive whether the user likes or marks as favorite to the event.
    - `patch{Like/Favorite}(token, eventId)`: Patch the like/favorite to the event with `PATCH /api/post/{like/favorite}/{eventId}/`.

### 10. EventPosting

- Props: 
    - `nickname`: Initially the user's nickname.
- States:
    - `eventTitle`: Initially an empty string `""`.
    - `eventOrganizer`: Fixed to `nickname`.
    - `startDate`: Initially an empty string `""`.
    - `endDate`: Initially an empty string `""`.
    - `eventPlace`: Initially an empty string `""`.
    - `eventTime`: Initially an empty string `""`.
    - `eventCategory`: Initially `1`. 1 represents `'festival'`, 0 represents `academic`
    - `eventContent`: Initially an empty string `""`.
    - `imageUri`: Initially null.
    - `startDatePick`: Initially false.
    - `endDatePick`: Initially false.
    - `exitConfirmDialog`: Initially false.
- Details:
    - Provides input fields for the user to enter the event's information.
        - Event Title
        - Start Date
        - End Date
        - Event Place
        - Event Time
        - Event Category
        - Event Content
        - Attach Photo Button
    - User can attach a photo from their gallery by clicking the "Attach Photo" button. Also can cancel attaching a photo by clicking same button.
    - User have to fill all the mandatory input fields(title, start date, place, time, category, content).
    - User can click the "Post Event" button to post the event.
    - If any of the mandatory input fields is missing when the user tries to post the event, display a warning message.
    - After successfully posting the event, the user is navigated to the BoardEventList screen.
    - User is protected from unexpected exit cases that causes losing all inputs user typed(i.e. click back button while typing), with warning dialog.

- Algorithms:
    - `onValueChange()`: Set user input of `eventTitle`, `eventPlace`, `eventTime`, `eventContent` to value.
    - `imageUri`: If false, user can attach a photo. If true, user can cancel attaching a photo.
    - `getImage.launch("image/*")`: Triggered when the user clicks the "Attach Photo" button when `imageUri` is false. Allow the user to select and attach a photo from their gallery.
    - `{start/end}DatePick`: Set to true if user clicks Date Pick button, then trigger DatePicker to be shown.
    - `checkPostFormat(eventTitle, startDate, endDate, eventPlace, eventTime, eventContent)`: Check that props matches the regulation of posting  when user clicks Post butto. Posting is possible only after passing this.
    - `buildRequestBody(token, imageUri, eventTitle, eventCategory, startDate, endDate, eventPlace, eventTime, eventContent)`: Convert props into RequestBody for server call after `checkPostFormat(...)` is passed.
    - `postEvent(RequestBodys)`: Post the event with `POST /api/post/`.
    - `exitConfirmDialog`: Set to true whenever user wants to exit the Post screen, then trigger warning dialog to be shown.

### 11. FavoriteEventList

- Props:
    - `userToken`: The token of the user whose favorite events are to be displayed.
- States:
    - `favoriteBoardList`: Initially an empty list `[]`.
- Details:
    - Displays a list of favorite events for a user.
    - Allows users to click on an event to view its details (same way as BoardEventList).
    - Group user is not supported this implementation because group user cannot mark favorite to any event.
- Algorithms:
    - `getFavoriteBoardList(userToken)`: Get a list of favorite events for the user with `Get /api/post/favorite`. The reponse is stored in `favoriteBoardList` and displayed.

### 12. TermsOfUse

- Props:
    - None.
- Details:
    - Displays the terms of use for the application on Terms and Policy Screen.

### 13. PrivacyPolicy

- Props:
    - None.
- Details:
    - Displays the privacy policy for the application on Terms and Policy Screen.

### 14. Logout

- Props:   
    - `userToken`: The token of the user whose favorite events are to be displayed.
- States:
    - `isLogoutModal`: Initially false.
    - `isLogoutClicked`: Initially false.
- Details:
    - Logout dialog appears when the user click the logout button. If user clicks yes button, the user is logged out and sent to the Login screen.
- Algorithms:
    - `isLogoutModal`: Set to true if user clicks logout button, then trigger Logout dialog to be shown.
    - `isLogoutClicked`: Set to true if user clicks yes button on logout button, then trigger `logout(...)` function.
    - `logout(userToken)`: Send logout request to server with `POST /api/logout`.
    - `resetUserData()`: After logout, reset user data saved in application.
    - `navigate()`: After logout, user is navigated to Login screen.
    - `popUpTo()`: After logout, clear all back stack to ensure user cannot navigate back into the app.

### 15. ChangePassword

- This implementation is not supported. If user wants to change the password, `3. ResetPassword` is alternarive way.

### 16. WithDraw

- This implementation is not supported. If user wants to change the password, `3. ResetPassword` is alternarive way.

## Implementation Details: Backend API

| URL | Method | Title |
| --- | --- | --- |
| base url = /api |  |  |
| 회원가입 |  |  |
| /verify_snu_email | Post | 회원가입 → 인증코드 발송용 이메일 입력 |
| /verify_code | Post | 인증코드 확인 |
| /check_nickname | Post | 닉네임 중복 체크 |
| /signup | Post | 회원가입 |
| 로그인 |  |  |
| /signin | Post | 로그인 |
| 로그아웃 |  |  |
| /find/logout | Post | 로그아웃 |
| 비밀번호 찾기 |  |  |
| /find/verify_email | Post | 비번찾기 → 인증코드 발송용 이메일 입력 |
| /verify_code | Post | 인증코드 확인 |
| /find/change_password | Post | 비밀번호 변경 |
| 홈화면 |  |  |
| /post/keyword/{keyword = ""}/festival/{is_festival}/date/{date}/{date} | Get | 오늘 예정된 행사 리스팅 |
| /post/recommend/ | Get | 개인 맞춤 추천 |
| 즐겨찾기 화면 |  |  |
| /post/favorite | Get | 즐겨찾기한 이벤트 리스팅 |
| 게시판 화면 |  |  |
| /post/{post_id} | Get | 이벤트 상세 페이지 |
| /post/keyword/{keyword}/festival/{is_festival}/date/{start_date}/{end_date}/ | Post | 이벤트 검색 & 필터링 |
| /post/like/{post_id}/ | Patch | 게시물 좋아요 |
| /post/favorite/{post_id}/ | Patch | 게시물 즐겨찾기 |
| /post/ | Post | 게시물 등록 |

## Testing Plan

### 1. Unit Testing & Integration Testing

During each iteration, we will test the code with the following frameworks.

- Kotlin: JUnit library
- Django: Python unit test

### Frontend

<img src="https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/114854099/1e522bc1-767d-4563-9b67-f22cb69fe222" width="700" height="600"/>

- Unit test: We aim to achieve 70% ~ 80% coverage for all classes we can test

<img src="https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/114854099/8ed9234d-2333-4366-b8d6-dec978b2af6d" width="800" height="600"/>

- UI test: Android Studio does not show coverage for UI test, so we aim to cover all the possible cases which can occur in frontend. As a result, we tested 99 cases and check all tests are passed.

### Backend
<img width="336" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/121419152/920e4985-aa58-4222-8cca-956bd048a557">

- Unit test: We aim to achieve 70% ~ 80% coverage for all classes we can test. 

### 2. User Acceptance Test

- You can see UAT result on this link (google sheet): [UAT result](https://docs.google.com/spreadsheets/d/12p2BqwzDBqiw2F6s_4j6pNaTkxWrLNac/edit#gid=1626487064)                 
- Please refer to the `Requirements and Specifications` document to see more details about each story.

Story #1-1: Sign up as an individual user.

Story #2-6: Use the feature ‘personalized recommendation’

Story #3-3: Searching Events in List View with Filters Applied

Story #3-4: Viewing events in detail

Story #3-7: Post a new event
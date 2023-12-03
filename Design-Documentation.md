# Design Documentation
**Rev. 2023/10/08 17:25 ver 1.0 (By Songmin Lee)**   
Initial Creation.  

**Rev. 2023/11/05 ver 1.1 (By Donghyun Yun)**.      
Update Data Model.  
Remove comment and report feature.
Update System Architecture.  
Removed redundant data model specification.  
Update API & external library usage details.  

**Rev. 2023/11/09 18:21 ver 1.2 (By Jun-Young Lee)**.      
Edit five key user stories.    
Fully remove comments in frontend components.  
Delete settings feature.   

**Rev. 2023/11/19 17:31 ver 1.3 (By Jun-Young Lee)**.      
Modify urls for backend api. 

**Rev. 2023/12/03 17:03 ver 1.4 (By SeongJun Jo)**.
update class diagrams
update implementation details      

# Members

안유리, 윤동현, 이성민, 이준영, 조성준

# System Architecture

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/121419152/98028d6c-e619-40a9-929f-ac89eacd185b)


# Class Diagrams and Data Model

## Frontend Class Diagrams

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/5df1c76a-5ad3-4e21-84c4-663a85831aef)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/6f7a0707-0381-4c89-b14c-0988d4037153)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/5b314bd1-d2f0-4f8b-b66c-99e6d17de5e6)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/f6aa23a0-1f82-45b0-8ac4-f191b7092362)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/4465c8ee-95e5-44ee-a95a-9abdf47907a5)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/c6a49336-c9f3-43f7-8208-200b3af5c135)

## Backend Class Diagrams

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/43c879e8-146b-464a-9c3b-74fc7d569114)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/e61a8217-93f1-41cf-9547-e3aeed6599e4)

## Data Model

<img width="1162" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/121419152/710b179a-1a17-4d6a-afd8-38a36f62bb33">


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
    - Takes a props and displays it. If user clickes Close button, `showEventCardPopup` is set to false and the dialog showing this is closed.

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
    - `showDialog` is set to true if user clickes Recommended Event button. Then it triggers to show the dialog of recommendation and calls `getRecommendationList(userToken)`.
    - `getRecommendationList(userToken)`: Gets a list of recommended events for the specified user with `GET /api/post/recommend`. The response is stored in the `recommendationList`.

### 8. BoardEventList

- Props: None required initially.
- States:
    - `events`: Initially an empty array to store event data.
    - `startDate`: Initially empty to represent the start date filter.
    - `endDate`: Initially empty to represent the end date filter.
    - `minLikes`: Initially empty to represent the minimum likes filter.
    - `maxLikes`: Initially empty to represent the maximum likes filter.
    - `minFavorites`: Initially empty to represent the minimum favorites filter.
    - `maxFavorites`: Initially empty to represent the maximum favorites filter.
    - `searchQuery`: Initially an empty string to store the search query and search keywords.
    - `selectedEventId`: Initially null to represent the ID of the selected event.
    - `isGroupUser`: Initially false, to determine whether the user is a group user.
- Details:
    - Displays a list of events with event details.
    - Provides a search bar to enter search queries and keywords.
    - Allows users to apply filters based on date, likes, favorites, and search keywords.
    - Users can scroll down to see more events.
    - If the user is a group user, a "Post Event" button is visible to allow group users to create events and be redirected to the Event Posting Page.
    - Clicking on an event will trigger the `onEventClick()` function to set the `selectedEventId`, and the user will be redirected to the Event Detail Page.
- Algorithms:
    - `onInit()`: Initially, fetches a list of events from the `/board/list` endpoint using the GET method and stores them in the `events` state.
    - `onStartDateFilterChange()` and `onEndDateFilterChange()`: Update the `startDate` and `endDate` states based on the selected start and end dates in the filter.
    - `onLikesFilterChange()`,`onFavoritesFilterChange()`: Update the corresponding filter states (e.g., `minLikes`, `maxLikes`) based on user input.
    - `onSearchInputChange()`:
        - Updates the `searchQuery` state based on user input in the search bar. Validates search queries according to the provided JSON format.
        - After updating the `searchQuery`, automatically trigger the `filterEvents()` function to perform a POST request to the `/board/list/search` API endpoint with the updated search query and filter criteria.
    - `onSearchKeywordApply(keyword)`:
        - Triggered when the user applies a search keyword (e.g., by pressing Enter in the search bar).
        - Update the `searchQuery` state with the provided keyword.
        - Automatically trigger the `filterEvents()` function to perform a POST request to the `/board/list/search` API endpoint with the updated search query and filter criteria.
    - `filterEvents()`:
        - Uses the POST method to call the `/board/list/search` endpoint with the request body containing all filter criteria (date, likes,  favorites) and the combined `searchQuery` (search keywords + user-entered search query).
        - Handle cases where there are no matching events and redirect to an empty list view page with a "No such Events" message.
    - `onEventClick(eventId)`:
        - Triggered when a user clicks on an event.
        - Set the `selectedEventId` state to the ID of the clicked event.
        - Redirect the user to the Event Detail Page using the `/board/list/{event_id}` API endpoint, where `{event_id}` is the `selectedEventId`.
    - `onPostEventClick()`:
        - Triggered when a group user clicks the "Post Event" button.
        - Redirect the user to the Event Posting Page.

### 9. EventDetail

Props:

- `eventId`: A required prop representing the ID of the event to be displayed in the detail view. This ID is used to fetch event details from the server.

States:

- `eventDetails`: Initially null, to store the detailed information of the event.
- `isLiked`: Initially false, to track whether the current user has liked this event.
- `isFavorite`: Initially false, to track whether the current user has marked this event sas a favorite.
- `likesCount`: Initially set to the initial number of likes for the event.
- `favoritesCount`: Initially set to the initial number of favorites for the event.
- `reportReason`: Initially an empty string to store the user's reason for reporting.
- `isGroupUser`: Initially false, to determine whether the user is a group user.
- `deleteConfirmation`: Initially false, to confirm the intent to delete the event.

Details:

- Displays detailed information about a specific event.
- Provides options to like and favorite the event.
- Group users have the ability to delete the event.
Algorithms:

- `onInit()`:
    - Fetches event details from the `/board/list/{event_id}` API endpoint using the GET method, where `{event_id}` is the value of the `eventId` prop.
    - Populates the `eventDetails` state with the fetched data.
    - Checks whether the current user has liked and favorited the event and updates the `isLiked` and `isFavorite` states accordingly.
    - Sets the `likesCount`, and `favoritesCount` states with the initial values from the fetched event data.
    - Checks the user's role (student or group) and updates the `isGroupUser` state accordingly.
- `onLikeToggle()`:
    - Toggles the user's like status for the event.
    - Sends a POST request to `/board/list/{event_id}/like` or `/board/list/{event_id}/unlike` based on the current `isLiked` state.
    - Updates the `isLiked` state, increments or decrements the `likesCount` state accordingly.
- `onFavoriteToggle()`:
    - Toggles the user's favorite status for the event.
    - Sends a POST request to `/board/list/{event_id}/favorite` or `/board/list/{event_id}/unfavorite` based on the current `isFavorite` state.
    - Updates the `isFavorite` state.
- `onReasonInputChange(input)`:
    - Updates the `reportReason` state with the user's reason input for reporting.
- `onDeleteConfirmation()`:
    - Toggles the `deleteConfirmation` state to confirm the intent to delete the event.
- `onDeleteEvent()`:
    - Sends a DELETE request to API endpoint, e.g., `/board/list/{event_id}/delete`, to delete the event and all associated fields.
    - Updates the UI to reflect the deletion and provides a confirmation message.

### 10. EventPosting

- Props: None required initially.
- States:
    - `eventName`: Initially an empty string to store the event name.
    - `startDate`: Initially empty to represent the start date.
    - `endDate`: Initially empty to represent the end date.
    - `eventPlace`: Initially an empty string to store the event place.
    - `eventOrganization`: Initially an empty string to store the event organization.
    - `eventTime`: Initially an empty string to store the event time (in hours and minutes).
    - `eventDetails`: Initially an empty string to store event details (up to 2000 characters).
    - `eventPhoto`: Initially null to represent the attached event photo.
- Details:
    - Provides input fields for the user to enter the event's basic information, including:
        - Event Name
        - Start Date
        - End Date
        - Event Place
        - Event Organization
        - Event Time (in Hours and Minutes)
        - Event Details (up to 2000 characters)
        - Attach Photo Button
    - Users can attach a photo from their gallery by clicking the "Attach Photo" button.
    - Users can fill in all the mandatory input fields.
    - Users can click the "Post Event" button to post the event to the server.
    - If any of the mandatory input fields are missing or empty when the user tries to post the event, display a warning message and prevent the event from being posted.
    - After successfully posting the event, the user is redirected to the EventList Component to view the updated event list.
- Algorithms:
    - `onEventNameChange()`, `onStartDateChange()`, `onEndDateChange()`, `onEventPlaceChange()`, `onEventOrganizationChange()`, `onEventTimeChange()`, `onEventDetailsChange()`:
        - Update the corresponding state based on user input in the input fields.
    - `onAttachPhoto()`:
        - Triggered when the user clicks the "Attach Photo" button.
        - Allow the user to select and attach a photo from their gallery.
        - Update the `eventPhoto` state with the selected photo.
    - `onPostEventClick()`:
        - Triggered when the user clicks the "Post Event" button.
        - Validate that all mandatory input fields (Event Name, Start Date, End Date, Event Place, Event Organization) are not empty.
        - If any of the mandatory input fields are empty, display a warning message and prevent the event from being posted.
        - If all mandatory input fields are filled, create a request body based on the input data and send a POST request to the `/board/list/post` API endpoint to post the event.
        - After a successful post, redirect the user to the List View Component to view the updated event list.

### 11. FavoriteEventList

- Props:
    - **`userId`**: The ID of the user for whom favorite events are to be displayed.
- States:
    - **`favoriteEvents`**: Initially an empty array to store favorite event data for the user.
- Details:
    - Displays a list of favorite events for a given user.
    - Allows users to click on an event to view its details.
    - If the user is a group user, a "Post Event" button is visible to allow group users to create events and be redirected to the Event Posting Page.
- Algorithms:
    - **`onInit(userId)`**: Fetches a list of favorite events for the specified user from the **`/board/favorite/{user_id}`** endpoint using the GET method and stores them in the **`favoriteEvents`** state.
    - Includes functions for handling user interactions such as liking an event, marking it as a favorite and reporting the event.

### 12. TermsOfUse

- Props:
    - None required initially.
- Details:
    - Displays the terms of use for the application.

### 13. PrivacyPolicy

- Props:
    - None required initially.
- Details:
    - Displays the privacy policy for the application.

### 14. ChangePassword

- Props:
    - None required initially.
- States:
    - `CurrentPassword`: Initially an empty string to store the input for authentication
    - `NewPassword`: Initially an empty string to store the input for changing password.
    - `NewPasswordCheck`: Initially an empty string to store the input and double-check the `NewPassword`
- Details:
    - `CurrentPassword` is filled by user and POST to server for authenticate. If authentication is passed, the `NewPassword` POST to server for changing the password to new one. Before that, `NewPasswordCheck` is compared with `NewPassword`, and if those are different, the changing is denied.
- Algorithms:
    - `onInit()` : Initially reset the textfield of three states.
    - `onCurrentPasswordInputChanged()` : Set `CurrentPassword` as input.
    - `onNewPasswordInputChanged()`: Set `NewPassword` as input.
    - `onNewPasswordCheckInputChanged()`: Set `NewPasswordCheck` as input.
    - `onCheckNewPassword()` : Compare `NewPassword` to `NewPasswordCheck` and return true if same, else false.
    - `onSummit()` : By `POST /setting/{user_id}/account/change_password`, `CurrentPassword` and `NewPassword` are sent to server. If `CurrentPassword` is correct, the password will be changed into `NewPassword` with toast, else error toast appears on the screen.

### 15. SignOut

- Props:
    - None required initially.
- States:
    - None initially.
- Details:
    - SignOut modal appears when the user click the log-out button, and the modal shows two options; Yes & No. If user clicks yes, the user is logged out and sent to the sign-in screen. Else, the modal is closed and nothing happens.
- Algorithms:
    - `onSignOut()` : With `POST /setting/{user_id}/signout`, the user’s log-in state is reversed and the user is sent to the sign-in screen with initial state.
    - `onCancel()` : Close the modal and nothing happens.

### 16. WithDraw

- Props:
    - None required initially.
- States:
    - `CheckWithdrawText` : Initially an empty string with placehold of certain word, to store the input of the user who really wants to withdraw.
- Details:
    - When the user wants to withdraw, notice the terms of withdraw and the user have to fill the textfield with the certain word ‘탈퇴하기’ for double-check the user’s will. If the word is incorrect, the withdraw button stays unclickable and else, the button turns into clickable and the user withdraws when click the button.
- Algorithms:
    - `onCheckWithdrawTextChanged()` : Set `CheckWithdrawText` as input.
    - `onWithDraw()` : With `POST /setting/{user_id}/account/withdraw`, the user’s information stored in server deleted, and the user is sent to the sign-in screen with initial state.

## Implementation Details: Backend API

| URL | Method | Title |
| --- | --- | --- |
| base url = /api/ |  |  |
| 회원가입 |  |  |
| /verify_snu_email | Post | 회원가입 → 인증코드 발송용 이메일 입력 |
| /verify_code | Post | 인증코드 확인 |
| /check_nickname | Post | 닉네임 중복 체크 |
| /signup | Post | 회원가입 |
| 로그인 |  |  |
| /signin | Post | 로그인 |
| 비밀번호 찾기 |  |  |
| /find/verify_email | Post | 비번찾기 → 인증코드 발송용 이메일 입력 |
| /find/verify_code | Post | 인증코드 확인 |
| /find/change_password | Post | 비밀번호 변경 |
| 홈화면 |  |  |
| /post/festival/1/date/{today_date}/{today_date}/ | Get | 오늘 예정된 행사 리스팅 |
| /post/festival/0or1/date/{date}/{date} | Get | 날짜 & 카테고리 변경 |
| /post/recommend/ | Get | 개인 맞춤 추천 |
| /post/{post_id} | Get | 이벤트 상세 조회 |
| 즐겨찾기 화면 |  |  |
| /favorite | Get | 즐겨찾기한 이벤트 리스팅 |
| 게시판 화면 |  |  |
| /post/start_date/{start_date} | Get | 오늘 이후의 모든 이벤트 리스팅 |
| /post/{post_id} | Get | 이벤트 상세 페이지 |
| /post/keyword/{keyword}/ | Post | json으로 이벤트 검색 & 필터링 |
| /post/like/<int:post_id> | Patch | 게시물 좋아요 |
| /post/favorite/<int:post_id>/ | Patch | 게시물 즐겨찾기 |
| /post/ | Post | 게시물 등록 |
| 설정 화면 |  |  |
| /setting/{user_id}/signout | Post | 로그아웃 |


## Testing Plan

### 1. Unit Testing & Integration Testing

During each iteration, we will test the code with the following frameworks. We aim to achieve code coverage over 80%. 

- Kotlin: JUnit library
- Django: Python unit test
- Integration Testing: Espresso for UI testing on Android

### 2. Acceptance Testing

Please refer to the Requirements and Specifications document to see more details about each story.

Story #1-1: Sign up as an individual user.

Story #2-6: Use the feature ‘personalized recommendation’

Story #3-3: Searching Events in List View with Filters Applied

Story #3-4: Viewing events in detail

Story #3-7: Post a new event
# Design Documentation

# Members

안유리, 윤동현, 이성민, 이준영, 조성준

# System Architecture

![Screenshot 2023-10-03 at 7.19.35 PM.png](Design%20Documentation%20d26058fd24c3470191d90c1c612707b6/Screenshot_2023-10-03_at_7.19.35_PM.png)

# Model

The following is a relation schema of our Django models.

![Screenshot 2023-10-03 at 7.26.11 PM.png](Design%20Documentation%20d26058fd24c3470191d90c1c612707b6/Screenshot_2023-10-03_at_7.26.11_PM.png)

# View

## 1. Sign in/Sign up

1. `/signin`
    - Contains `Signin` component
    - User can login with entering SNU email and password
    
    The props are: None
    
2. `/signup`
    - Contains `Signup` component
    - User can create a new account for Haengsha app
    
    The props are: None
    
3. `/reset_password`
    - A user receives an email which has a link to reset password if the user provides SNU email.
    - After that, the user can change password (by visiting My Change password Page)

## 2. My Page

1. `/mypage`
    - A user can show his/her personal information.
2. `/mypage/profile`
    - A user can renew profile image.
    - A user can modify name or department.
3. `/mypage/password`
    - A user can change password.

## 3. Home

1. `/home`
    - contains `Calendar` `EventItemList` components
    - User can view the date, list of events
2. `/home/event`
    - contains `EventItemList` component
    - User can view the each event of the list

1. `/home/event/{event_id}`
    - contains `EventItemDetail` component
    - User can view the detailed information of the event

1. `/home/recommend?user_id={user_id}`
    - contains `RecommendEvent` component
    - User can view the events that personally recommended by ML feature

## 4. **Board**

1. `/board/list`
    - Contains `EventList` component
    - Users can view a list of events on the Haengsha app board, along with filter options.
    
    Props:
    
    - None
2. `/board/list/{event_id}`
    - Contains `EventDetails` component
    - Users can view the details of a specific event, including the description and a list of comments.
    
    Props:
    
    - `event_id` (parameter in the URL): Identifies the event being viewed.
3. `/board/list/search`
    - Contains `SearchResults` component
    - Users can view board contents that fit a specific search key.
    
    Props:
    
    - None
4. `/board/list/{event_id}/like`
    - Contains `LikeEvent` component
    - Users can like a specific event.
    
    Props:
    
    - `event_id` (parameter in the URL): Identifies the event being liked.
5. `/board/list/{event_id}/favorite`
    - Contains `FavoriteEvent` component
    - Users can mark an event as a favorite.
    
    Props:
    
    - `event_id` (parameter in the URL): Identifies the event being marked as a favorite.
6. `/board/list/post`
    - Contains `CreatePost` component
    - Users can write a new post or event on the Haengsha app board.
    
    Props:
    
    - None
7. `/board/list/{event_id}/report`
    - Contains `ReportEvent` component
    - Users can report an event as inappropriate.
    
    Props:
    
    - `event_id` (parameter in the URL): Identifies the event being reported.
8. `/board/list/{event_id}/comment`
    - Contains `CreateComment` component
    - Users can write a new comment on a specific event.
    
    Props:
    
    - `event_id` (parameter in the URL): Identifies the event for which the comment is being created.
9. `/board/list/{comment_id}/report`
    - Contains `ReportComment` component
    - Users can report a comment as inappropriate.
    
    Props:
    
    - `comment_id` (parameter in the URL): Identifies the comment being reported.

## 5. Favorites

1. `/favorites`

- contains `FavoriteEventList` component
- User can view the list of the events bookmarked by the user

### 6. Settings

1. `/settings`

- contains `SettingList` components
- User can view the list of settings like `myaccount`, `signout` etc.

2.`/settings/report`

- contains `Report` components
- User can view the process how to report to administrator

3. `/settings/terms`

- contains `TermsOfUse` component
- User can view the terms of app usage

4. `/settings/policy`

- contains `PrivacyPolicy` component
- User can view the privacy policy of the app

`5. /settings/signout`

- contains `SignOut` component
- User can signout the app

6. `/settings/myaccount`

- contains `AccountSetting` component
- User can view and change the user infomation

7. `/settings/myaccount/password`

- contains `ChangePassword` component
- User can change the password
- Requires authentication with current password

8. `/setting/myaccount/withdrawal`

- contains `WithDraw` component
- User can withdraw the app
- Requires verification by typing specific word

## Design Details: Frontend Components

### 1. Signin (first page)

- Props
    - None
- States
    - `email`: Initially null.
    - `password`: Initially null.
- Details
    - After mounting, `onInit()` is called.
    - This component displays a login form. It contains:
        - Email input, tied to callbacks `onEmailInputChanged()`.
        - Password input, tied to callbacks `onPasswordInputChanged()`.
        - Signin button
    - On clicking signin button, `onSigninClicked()` is called.
    - On clicking signup button, the user is redirected by **pushing history** to `/signup`.
    - On clicking forgotpassword button, the user is redirected to `/find`.
- Algorithms
    - `onInit()`: If the user is already logged-in, the user is redirected by **pushing history** to `/home/event`
    - `onEmailInputChanged()`: Set `email` state as input.
    - `onPasswordInputChanged()`: Set `password` state as input.
    - `onSigninClicked()`: Send request `PUT /api/signin` with JSON body; its `email` field is the argument `email`, and its `password` field is the argument `password`.

### 2. Signup

- Props
    - None
- States
    - `email`: Initially an empty string (`''`).
    - `code`: Initially null.
    - `password`: Initially an empty string (`''`).
    - `nickname`: Initially an empty string (`''`).
    - `department`: Initially an empty string (`''`).
    - `class`: Initially an empty string (`''`).
    - `interest`: Initially an empty string (`''`).
- Details
    - After mounting, `onInit()` is called.
    - This component displays a signup form. It contains:
        - Email input, tied to callbacks `onEmailInputChanged()`.
        - Code input, tied to callbacks `onCodeInputChanged()`.
        - Password input, tied to callbacks `onPasswordInputChanged()`.
        - Nickname input, tied to callbacks `onNicknameChanged()`.
        - Department input, tied to callbacks `onDepartmentChanged()`.
        - Class input, tied to callbacks `onClassChanged()`.
        - Interest input, tied to callbacks `onInterestChanged()`.
    - Signup button
    - On clicking signup button, `onSignupClicked()` is called, and the user is redirected by **pushing history** to `/signin`.
- Algorithms
    - `onInit()`: If the user is already logged-in, the user is redirected by **pushing history** to `/home/event`
    - `onEmailInputChanged()`: Set `email` state as input.
    - `onVerifyEmailClicked()`: Send request `POST /api/signup/verify_email` with JSON body; its `email` field is the argument `email`.
    - `onVerifyCodeClicked()`: Send request `POST /api/signup/verify_code` with JSON body; its `code` field is the argument `code`.
    - `onPasswordInputChanged()`: Set `password` state as input.
    - `onNicknameInputChanged()`: Set `nickname` state as input.
    - `onDepartmentChanged()`: Set `department` state as input.
    - `onClassChanged()`: Set `class` state as input.
    - `onInterestChanged()`: Set `interest` state as input.
    - `onTermsClicked()`: Redirect to Terms page.
    - `onSigninClicked()`: Send request `PUT /api/signin` with JSON body; its `email` field is the argument `email`, and its `password` field is the argument `password`, and so on.

### 3. ResetPassword

- Props
    - None
- States
    - `email`: Initially an empty string (`''`).
    - `code`: Initially null.
    - `password`: Initially an empty string (`''`).
- Details
    - After mounting, `onInit()` is called.
    - This component displays a signup form. It contains:
        - Email input, tied to callbacks `onEmailInputChanged()`.
        - Code input, tied to callbacks `onCodeInputChanged()`.
    - changePassword button
    - On clicking changePassword button, `onChangePasswordClicked()` is called, and the user is redirected by **pushing history** to `/`.
- Algorithms
    - `onInit()`: If the user is already logged-in, the user is redirected by **pushing history** to `/home/event`
    - `onEmailInputChanged()`: Set `email` state as input.
    - `onVerifyEmailClicked()`: Send request `POST /api/find/verify_email` with JSON body; its `email` field is the argument `email`.
    - `onVerifyCodeClicked()`: Send request `POST /api/find/verify_code` with JSON body; its `code` field is the argument `code`.
    - `onPasswordInputChanged()`: Set `password` state as input.
    - `onChangePasswordClicked()`: Send request  `POST /api/change_password` with JSON body;  its `password` field is the argument `password.`

### 4. Calendar

- Props
    - None
- States
    - `date` : The specific date like “2023-05-03”. Initially an empty string ````.
- Details
    - After composing, `onInit()` is called.
    - This component shows the month-date-day and is initially focused on today. The user can change the date.
    - Clicking the date item calls `onDateClick()`
    - Clicking the calendar icon calls `onCalendarClick()`
- Algorithms
    - `onInit()` : Get date information from device.
    - `onDateClick()` : Set the `date` state as selected date and request `GET /home/event/filter?category={category}&date={date}` to fetch the event data.
    - `onCalendarClick()` : Open the datepicker modal of android device. The process of changing date is same as `onDateClick()`

### 5**. EventItemList**

- **Props:**
    - `date`: The date for which events are to be displayed.
- **States:**
    - `events`: Initially an empty array to store event data for the specified date.
    - `selectedEventId`: Initially null to represent the ID of the selected event.
- **Details:**
    - Displays a list of events for a particular day with event details.
    - Allows users to click on an event to view its details.
    - If the user is a group user, a "Post Event" button is visible to allow group users to create events and be redirected to the Event Posting Page.
    - Clicking on an event will trigger the `onEventClick()` function to set the `selectedEventId`, and the user will be redirected to the Event Detail Page.
- **Algorithms:**
    - `onInit(date)`: Fetches a list of events for the specified date from the `/board/list/{date}` endpoint using the GET method and stores them in the `events` state.
    - `onEventClick(eventId)`: Triggered when a user clicks on an event. Sets the `selectedEventId` state to the ID of the clicked event and redirects the user to the Event Detail Page using the `/board/list/{event_id}` API endpoint, where `{event_id}` is the `selectedEventId`.
    - `onPostEventClick()`: Triggered when a group user clicks the "Post Event" button. Redirects the user to the Event Posting Page.

### 6**. EventItemDetail**

- Props:
    - `eventId`: The ID of the event to be displayed.
- States:
    - `eventDetails`: Initially an empty object to store detailed information about the event.
- Details:
    - Displays detailed information about a single event, including its description and a list of comments.
    - Provides options for users to like the event, mark it as a favorite, write a new comment, and report the event.
- Algorithms:
    - `onInit(eventId)`: Fetches detailed information about the specified event from the `/board/list/{event_id}` endpoint using the GET method and stores it in the `eventDetails` state.
    - Includes functions for handling user interactions such as liking the event, marking it as a favorite, writing a new comment, and reporting the event.

### 7**. RecommendEvent**

- Props:
    - `userId`: The ID of the user for whom recommendations are to be displayed.
- **States:**
    - `recommendedEvents`: Initially an empty array to store recommended event data for the user.
- Details:
    - Displays a list of recommended events for a given user.
    - Allows users to click on an event to view its details.
    - If the user is a group user, a "Post Event" button is visible to allow group users to create events and be redirected to the Event Posting Page.
- Algorithms:
    - `onInit(userId)`: Fetches a list of recommended events for the specified user from the `/board/recommend/{user_id}` endpoint using the GET method and stores them in the `recommendedEvents` state.
    - Includes functions for handling user interactions such as liking an event, marking it as a favorite, writing a new comment, and reporting the event.

### 8. EventList

- Props: None required initially.
- States:
    - `events`: Initially an empty array to store event data.
    - `startDate`: Initially empty to represent the start date filter.
    - `endDate`: Initially empty to represent the end date filter.
    - `minLikes`: Initially empty to represent the minimum likes filter.
    - `maxLikes`: Initially empty to represent the maximum likes filter.
    - `minComments`: Initially empty to represent the minimum comments filter.
    - `maxComments`: Initially empty to represent the maximum comments filter.
    - `minFavorites`: Initially empty to represent the minimum favorites filter.
    - `maxFavorites`: Initially empty to represent the maximum favorites filter.
    - `searchQuery`: Initially an empty string to store the search query and search keywords.
    - `selectedEventId`: Initially null to represent the ID of the selected event.
    - `isGroupUser`: Initially false, to determine whether the user is a group user.
- Details:
    - Displays a list of events with event details.
    - Provides a search bar to enter search queries and keywords.
    - Allows users to apply filters based on date, likes, comments, favorites, and search keywords.
    - Users can scroll down to see more events.
    - If the user is a group user, a "Post Event" button is visible to allow group users to create events and be redirected to the Event Posting Page.
    - Clicking on an event will trigger the `onEventClick()` function to set the `selectedEventId`, and the user will be redirected to the Event Detail Page.
- Algorithms:
    - `onInit()`: Initially, fetches a list of events from the `/board/list` endpoint using the GET method and stores them in the `events` state.
    - `onStartDateFilterChange()` and `onEndDateFilterChange()`: Update the `startDate` and `endDate` states based on the selected start and end dates in the filter.
    - `onLikesFilterChange()`, `onCommentsFilterChange()`, `onFavoritesFilterChange()`: Update the corresponding filter states (e.g., `minLikes`, `maxLikes`) based on user input.
    - `onSearchInputChange()`:
        - Updates the `searchQuery` state based on user input in the search bar. Validates search queries according to the provided JSON format.
        - After updating the `searchQuery`, automatically trigger the `filterEvents()` function to perform a POST request to the `/board/list/search` API endpoint with the updated search query and filter criteria.
    - `onSearchKeywordApply(keyword)`:
        - Triggered when the user applies a search keyword (e.g., by pressing Enter in the search bar).
        - Update the `searchQuery` state with the provided keyword.
        - Automatically trigger the `filterEvents()` function to perform a POST request to the `/board/list/search` API endpoint with the updated search query and filter criteria.
    - `filterEvents()`:
        - Uses the POST method to call the `/board/list/search` endpoint with the request body containing all filter criteria (date, likes, comments, favorites) and the combined `searchQuery` (search keywords + user-entered search query).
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
- `isFavorite`: Initially false, to track whether the current user has marked this event as a favorite.
- `comments`: Initially an empty array to store comments associated with the event.
- `commentInput`: Initially an empty string to store the user's input for adding a new comment.
- `likesCount`: Initially set to the initial number of likes for the event.
- `commentsCount`: Initially set to the initial number of comments for the event.
- `favoritesCount`: Initially set to the initial number of favorites for the event.
- `reportReason`: Initially an empty string to store the user's reason for reporting.
- `isGroupUser`: Initially false, to determine whether the user is a group user.
- `deleteConfirmation`: Initially false, to confirm the intent to delete the event.

Details:

- Displays detailed information about a specific event.
- Provides options to like and favorite the event.
- Displays comments associated with the event and allows users to add comments.
- Users can report the event or individual comments, with the ability to provide a reason for reporting.
- Group users have the ability to delete the event and all associated comments.

Algorithms:

- `onInit()`:
    - Fetches event details from the `/board/list/{event_id}` API endpoint using the GET method, where `{event_id}` is the value of the `eventId` prop.
    - Populates the `eventDetails` state with the fetched data.
    - Checks whether the current user has liked and favorited the event and updates the `isLiked` and `isFavorite` states accordingly.
    - Fetches comments associated with the event and populates the `comments` state.
    - Sets the `likesCount`, `commentsCount`, and `favoritesCount` states with the initial values from the fetched event data.
    - Checks the user's role (student or group) and updates the `isGroupUser` state accordingly.
- `onLikeToggle()`:
    - Toggles the user's like status for the event.
    - Sends a POST request to `/board/list/{event_id}/like` or `/board/list/{event_id}/unlike` based on the current `isLiked` state.
    - Updates the `isLiked` state, increments or decrements the `likesCount` state accordingly.
- `onFavoriteToggle()`:
    - Toggles the user's favorite status for the event.
    - Sends a POST request to `/board/list/{event_id}/favorite` or `/board/list/{event_id}/unfavorite` based on the current `isFavorite` state.
    - Updates the `isFavorite` state.
- `onCommentInputChange(input)`:
    - Updates the `commentInput` state with the user's comment input.
- `onCommentSubmit()`:
    - Sends a POST request to `/board/list/{event_id}/comment` to add the user's comment to the event.
    - Refreshes the comments list with the updated comments and increments the `commentsCount` state.
- `onCommentReport(commentId)`:
    - Sends a POST request to `/board/list/{event_id}/{comment_id}/report` to report a specific comment.
    - Updates the UI to reflect the reported comment.
- `onEventReport()`:
    - Prompts the user to provide a reason for reporting the event.
    - Sends a POST request to `/board/list/{event_id}/report` to report the event along with the provided reason.
    - Displays a confirmation message to the user and warns about the misuse of the report system.
- `onReasonInputChange(input)`:
    - Updates the `reportReason` state with the user's reason input for reporting.
- `onDeleteConfirmation()`:
    - Toggles the `deleteConfirmation` state to confirm the intent to delete the event.
- `onDeleteEvent()`:
    - Sends a DELETE request to API endpoint, e.g., `/board/list/{event_id}/delete`, to delete the event and all associated comments.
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
    - Includes functions for handling user interactions such as liking an event, marking it as a favorite, writing a new comment, and reporting the event.

### 12. **SettingList**

- Props**:**
    - None required initially.
- Details**:**
    - Displays a list of settings such as  `myaccount`, `change_password`, `signout` etc.
- Algorithms:
    - Includes functions for handling user interactions such as changing account settings, updating passwords, and signing out.

### 13**. Report**

- Props:
    - `reportType`: Indicates whether the report is for an event or a comment.
    - `entityId`: The ID of the event or comment being reported.
- States:
    - `reportDetails`: Initially an empty object to store details about the entity being reported.
- Details:
    - Displays a form for users to submit a report for an event or comment.
    - Collects information such as the reason for the report and any additional comments.
- Algorithms:
    - `onInit(reportType, entityId)`: Fetches details about the entity being reported from the appropriate endpoint (e.g., `/board/list/{event_id}/report`, `/board/list/{comment_id}/report`) using the GET method and stores them in the `reportDetails` state.
    - Includes functions for submitting the report form.

### 14**. TermsOfUse**

- Props:
    - None required initially.
- Details:
    - Displays the terms of use for the application.

### 15. PrivacyPolicy

- Props:
    - None required initially.
- Details:
    - Displays the privacy policy for the application.

### 16. AccountSetting

- Props:
    - **`userInfo`** : The json data of the user that is used to display the `userNickname`, `userInterest`,  `userEmail`, `historyCollectPermission`
- States:
    - `userNickname` : Nickname of the user
    - `userInterest` : Field that is interesting to  the user
    - `userEmail` : Email of the user
    - `historyCollectPermission` : User’s permission on the collecting the user’s app history.
    - All of the above state are initially set on the SignIn process.
- Details:
    - Displays detailed information about the user, including username, email, and other relevant details.
    - Allows users to update their account information, especillay `userInterest` and `historyCollectPermission`.
- Algorithms:
    - **`onInit(userId)`**: Fetches detailed information about the specified user from the **`/user/account/{user_id}`** endpoint using the GET method and stores it in the `userInfo`.
    - Includes functions for handling user interactions such as updating account information.

### 17. ChangePassword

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

### 18. SignOut

- Props:
    - None required initially.
- States:
    - None initially.
- Details:
    - SignOut modal appears when the user click the log-out button, and the modal shows two options; Yes & No. If user clicks yes, the user is logged out and sent to the sign-in screen. Else, the modal is closed and nothing happens.
- Algorithms:
    - `onSignOut()` : With `POST /setting/{user_id}/signout`, the user’s log-in state is reversed and the user is sent to the sign-in screen with initial state.
    - `onCancle()` : Close the modal and nothing happens.

### 19. WithDraw

- Props:
    - None required initially.
- States:
    - `CheckWithdrawText` : Initially an empty string with placehold of certain word, to store the input of the user who really wants to withdraw.
- Details:
    - When the user wants to withdraw, notice the terms of withdraw and the user have to fill the textfield with the certain word ‘탈퇴하기’ for double-check the user’s will. If the word is incorrect, the withdraw button stays unclickable and else, the button turns into clickable and the user withdraws when click the button.
- Algorithms:
    - `onCheckWithdrawTextChanged()` : Set `CheckWithdrawText` as input.
    - `onWithDraw()` : With `POST /setting/{user_id}/account/withdraw`, the user’s information stored in server deleted, and the user is sent to the sign-in screen with initial state.

### Design Details: Backend API

| URL | Method | Title |
| --- | --- | --- |
| base url = /api/ |  |  |
| 회원가입 |  |  |
| /signup/verify_email | Post | 회원가입 → 인증코드 발송용 이메일 입력 |
| /signup/verify_code | Post | 인증코드 확인 |
| /signup/check_nickname | Post | 닉네임 중복 체크 |
| /signup | Post | 회원가입 |
| 로그인 |  |  |
| /signin | Post | 로그인 |
| 비밀번호 찾기 |  |  |
| /find/verify_email | Post | 비번찾기 → 인증코드 발송용 이메일 입력 |
| /find/verify_code | Post | 인증코드 확인 |
| /find/change_password | Post | 비밀번호 변경 |
| 홈화면 |  |  |
| /home/event | Get | 오늘 예정된 행사 리스팅 |
| /home/event/filter?category={category}&date={date} | Get | 날짜 & 카테고리 변경 |
| /home/event/recommend?user_{user_id} | Get | 개인 맞춤 추천 |
| /home/event/{event_id} | Get | 이벤트 상세 조회 |
| 즐겨찾기 화면 |  |  |
| /favorite | Get | 즐겨찾기한 이벤트 리스팅 |
| 게시판 화면 |  |  |
| /board/list | Get | 오늘 이후의 모든 이벤트 리스팅 |
| /board/list/{event_id} | Get | 이벤트 상세 페이지 |
| /board/list/search | Post | json으로 이벤트 검색 & 필터링 |
| /board/list/{event_id}/like | Post,Delete | 게시물 좋아요 |
| /board/list/{event_id}/favorite | Post,Delete | 게시물 즐겨찾기 |
| /board/list/post | Post | 게시물 등록 |
| /board/list/{event_id}/report | Post | 게시물 신고 |
| /board/list/{event_id}/comment | Post | 게시물 댓글 작성 |
| /board/list/{event_id}/{comment_id}/report | Post | 댓글 신고 |
| 설정 화면 |  |  |
| /setting/{user_id}/signout | Post | 로그아웃 |
| /setting/{user_id}/account | Get,Post | 유저 계정 정보 수정 (관심사 & 트래킹) |
| /setting/{user_id}/account/change_password | Post | 비밀번호 변경 |
| /setting/{user_id}/account/withdraw | Delete | 회원탈퇴 |

## Testing Plan

### 1. Unit Testing & Integration Testing

During each iteration, we will test the code with the following frameworks. We aim to achieve code coverage over 80%. 

- Kotlin: JUnit library
- Django: Python unit test
- Integration Testing: Espresso for UI testing on Android

### 2. Acceptance Testing

Story #2: Sign in

Story #4.1: Scroll event list in home page 

Story #4.6: Use the feature ‘personalized recommendation’

Story #5-2: Display a filtered set of events in list view

Story #5-9: Post a new event
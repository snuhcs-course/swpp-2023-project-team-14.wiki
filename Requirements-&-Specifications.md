# Requirements & Specifications

# Members

안유리, 윤동현, 이성민, 이준영, 조성준

# Project Abstract

“Haengsha” is a service that consolidates dispersed on-campus information about social and academic events into a single visually intuitive platform, featuring a prominent weekly calendar at the top and a comprehensive list of events under it. This user-friendly interface ensures that the SNU community can easily stay up-to-date on upcoming events, complete with personalized recommendations tailored to individual interests. Moreover, event organizers benefit from a streamlined process for effectively disseminating their events with a wide audience.

# Customers

All SNU students who are interested in on-campus events. 

Event organizers who would like to promote new events.

# Competitive Landscape

Currently, numerous SNU events, including seminars, student-organized social gatherings, and academic activities are scattered across various platforms and primarily presented in a list format. For example, most seminars and academic events find their place on departmental websites and are disseminated via email notifications, while student-hosted events are primarily promoted through KakaoTalk chat rooms and Everytime event boards. The absence of a unified platform that visually aggregates this information poses challenges for students in effectively discovering events aligned with their interests. Thus, there is a pressing need for a centralized event platform.
The subsequent table provides a comparison of “Haengsha” and its rival services, highlighting their respective features.

| Service Name | Platform | Coverage | Presentation | Duration | Scope |
| --- | --- | --- | --- | --- | --- |
| KakaoTalk Group Chat | Mobile/Web | Department-specific | List | Indefinite | Student Council Events / Department-specific Events / Major Schoolwide Events |
| Everytime | Mobile/Web | All registered SNU students | List | Indefinite | Student Council Events / Student-organized Events / Major Schoolwide Events |
| Departmental Websites | Web | Department-specific | List | Indefinite | Department-specific Events / Major Schoolwide Events |
| Email | Mobile/Web | All SNU students | List | Indefinite | Major Schoolwide Events / Department-specific Events / All Internal Academic Seminars / Academic Events |
| Student Council Calendar | Web | Club Organizers | Calendar | Only during recruitment period | Student-organized Events |
| Haengsha | Mobile | All registered SNU students | List & Calendar | One Year | Student-organized Events / Major Schoolwide Events / Department-specific Events / All Internal Academic Seminars / Academic Events |

# Functional Requirements

## Story #1: User Page

## Story #1-1: Sign up as an individual user.

### User story

`As a`  individual non-member, 

`I can` enter my information and create a new account 

`so that` I can register as a individual user.

### User Acceptance Criteria

`Scenario` User clicks “회원가입하기” button on the main page and clicks “개인 유저 가입하기”.

`Given` the user has written `example@snu.ac.kr` in an email address form 

`When` the user clicks sign up button 

`Then` ****the user should see “The link for signing up is sent to your email” and the mail which contains the sign up link should be sent to `example@snu.ac.kr`.

`Given` the user has given ID not already taken, same password to password and password confirmation, name, department to create an account 

`When` the user clicks a submit button 

`Then` the account with given information(ID, password, name, department) should be created and the user should be logged in and redirected to the public calendar page. 

### Use case

| Goal | Create a new account for non-member |
| --- | --- |
| Primary actor | SNU students |
| Scope | Sign up page |
| Level | Non-member |
| Precondition | User has not created an account with the SNU email |
| Success end | User can access the public calendar page.  |
| Failure end | Redirect to the first page. |
| Trigger | User clicks “회원가입하기” on the main page and clicks “개인 유저 가입하기”. |
| Main success scenario | 1. Verify via SNU email<br/>    1.1. The main page shows a form for SNU email.    1.2. A user writes the SNU email address and clicks a “인증번호 발송” button.<br/>        1.2.1. The SNU id is automatically set as the user’s id.<br/>    1.3. The “인증번호 6자리” field appears on the same page.<br/>    1.4. The user gets a verification code via his/her SNU email address.<br/>    1.5. The user enters the code into the “인증번호 6자리” field.<br/>    1.6. The user clicks “다음” button.<br/>2. Set password<br/>    2.1. The sign up page shows a form for password and password confirmation.<br/>    2.2. The user fills out the forms and clicks the “다음” button.<br/>3. Enter information<br/>    3.1. The sign up page shows a form for nickname, department, class, and a field of interest.<br/>    3.2. The user fills out the forms and clicks the “다음” button.<br/>4. Agree on privacy policy<br/>    4.1. The sign up page shows a link to terms of service.<br/>    4.2. The users checks checkboxes and clicks “동의 후 회원가입” button<br/>5. Welcome page<br/>    5.1. The sign up page shows “행샤 가입이 완료되었습니다!”<br/>    5.2. The user becomes logged in and is redirected to the public calendar page when he clicks “행샤 둘러보기” button. |
| Extensions (error scenarios) | 1. The email does not exist.<br/>2. The user puts an already existing ID.<br/>3. The user does not fill all forms in the sign up page.<br/>4. Values in Password and Password confirmation are different. |
| Variations (alternative scenarios) | - |

## Story #1-2: Sign up as an group user.

### User story

`As a` non-member who leads a group, 

`I can` enter my group’s information and create a new account for my group

`so that` I can register as a group user.

### User Acceptance Criteria

`Scenario` user clicks the “회원가입 하기” button on the first page and clicks “단체 유저 가입하기”

`Given` the user enters the information page for group leader

`When` the user clicks “단체 유저 가입하기” button 

`Then` ****the user should see “How to authenticate your group” page.

### Use case

| Goal | Create a new account for non-member |
| --- | --- |
| Primary actor | SNU students who are the group leader |
| Scope | Sign up page |
| Level | User |
| Precondition | User has not created an account with the SNU email |
| Success end | User can access the public calendar page.  |
| Failure end | Redirect to the first page. |
| Trigger | User clicks “회원가입하기” on the main page and clicks “개인 유저 가입하기”. |
| Main success scenario | 1. The main page shows the way to authenticate his/her group.<br/>2. The user sends an email including the group name, user name and documents to verify his/her group to the admin email.<br/>3. Admin register the group user account and sends an email to the user.<br/>4. The user can log in using the account information sent via email. |
| Extensions (error scenarios) | Redirect to the first page |
| Variations (alternative scenarios) | - |

## Story #1-3: Sign in

### User story

`As a` registered user, 

`I can` authenticate myself as a member and get into the app, 

`so that` I can access the main page and view other features on the app.

### User Acceptance Criteria

`Scenario` 

`Given` the user has created an account of which ID is `example_snu_id`, password is `example_pw` and filled out the form (`example_snu_id` and `example_pw` respectively) 

`When` the user clicks sign in button 

`Then` the user should be logged in with the corresponding account and redirected to the public calendar page.

### Use case

| Goal | Make members sign in the app  |
| --- | --- |
| Primary actor | SNU students |
| Scope | Sign in page |
| Level | User |
| Precondition | User who has an account has not signed in yet |
| Success end | The user becomes logged in and is redirected to the public calendar page. |
| Failure end | Redirect to the first page |
| Trigger | User enters id/pw and clicks “로그인하기” button.  |
| Main success scenario | 1. The main page shows a form for ID(SNU email) and password.<br/>2. The user fills out ID and password and clicks the “로그인 하기” button.<br/>3. The user becomes logged in and is redirected to the public calendar page. |
| Extensions (error scenarios) | 1. There is no user matching the provided ID and password.<br/>2. The user does not fill ID or password. |
| Variations (alternative scenarios) | - |

## Story #1-4: Reset password when forgotten

### User story

`As a` registered user, 

`I can` send an email to my SNU email and reset my password, 

`so that` I can sign in the app when I forget my password.

### User Acceptance Criteria

`Given` the user has not logged in yet

`When` the user clicks “비밀번호 찾기” link on the main page. 

`Then` the user should be redirected to reset password page.

`Given` the user has created an account of which ID is `example_snu_id`  and filled out the form in the reset password page 

`When` the user clicks the submit button 

`Then` the mail that contains temporary new password should be sent to `example_snu_id@snu.ac.kr`

### Use case

| Goal | Change password when the user forgets his/her own password |
| --- | --- |
| Primary actor | SNU students |
| Scope | Reset password page |
| Level | User |
| Precondition | User who has an account has not signed in yet |
| Success end | The user is redirected to the first page with new password |
| Failure end | The user is redirected to the first page without new password |
| Trigger | User clicks “비밀번호 찾기” link on the main page |
| Main success scenario | 1. The reset password page shows a form for SNU email.<br/>2. Verify via SNU email<br/>    2.1. A user writes the SNU email address and clicks a “인증번호 발송” button.<br/>    2.2. The “인증번호 6자리” field appears on the same page.<br/>    2.3. The user gets verification code via his/her SNU email address.<br/>    2.4. The user enters the code into the “인증번호 6자리” field.<br/>    2.5. The user clicks “다음” button.<br/>3. Reset password<br/>    3.1. The sign up page shows a form for password and password confirmation.<br/>    3.2. The user fills out the forms and clicks the “변경 완료하기” button.<br/>4. The user is redirected to the main page |
| Extensions (error scenarios) | 1. There is no user matching the provided email.<br/>2. The user does not fill email. |
| Variations (alternative scenarios) | - |

## Story #1-5: Change the password

### User story

`As a` student eager to change the password,

`I can` set another password and click the “비밀번호 변경” 버튼,

`so that` I can change the password.

### User Acceptance Criteria

1. **Given** the user change  the password from “godti1010“ to “godti1919”  **When** the user clicks “비밀번호 변경” button **Then** the user should see “비밀번호가 변경되었습니다” and the user’s password be changed.

### Use Case

| Goal | User wants to change the password |
| --- | --- |
| Primary actor | All user |
| Scope | Account  page |
| Level | User |
| Precondition | User is at the Account Screen with no modal opened |
| Success end | user enter the current password correctly and user type another password from last one, and user change the password. |
| Failure end | user type the current password incorrectly or user type the same password as current one or user didn’t submit appropriate password form<br/>user cannot change the password |
| Trigger | User enters Account page and user click the “비밀번호 변경하기” |
| Main success scenario | 1. Change password<br/>    1.1. The account page shows a form for new password(include confirmation) and current password.<br/>    1.2. A user writes the current password<br/>    1.3. A user writes the new password and confirm the new password and then clicks a “비밀번호 변경” button.<br/>    1.4. The “비밀번호가 변경되었습니다” message appears on the same page. |
| Extensions (error scenarios) | user cannot change the password.<br/>user cannot scroll down the settings |
| Variations (alternative scenarios) | 3. User scroll the list horizontally<br/>    3.1 The list remains same |

## Story #1-6: Account Deactivation

### User story

`As a` student eager to deactivate account,

`I can` click the button on the page,

`so that` I can deactivate account.

### User Acceptance Criteria

1. **Given** the user check the “동의합니다”  **When** the user clicks “확인”  **Then** the user should see “회원탈퇴가 완료되었습니다.” 
2. **Given** the user does not check the “동의합니다”  **When** the user clicks “확인”  **Then** the “확인” should be unactivated.
3. **Given** the user check the “동의합니다”  **When** the user clicks “취소”  **Then** nothing happens and pop down the “탈퇴하기”

### Use case

| Goal | User wants to deactivate account |
| --- | --- |
| Primary actor | All user |
| Scope | Account  page |
| Level | User |
| Precondition | User is at the Account Screen with no modal opened |
| Success end | user account deactivate |
| Failure end | user account is not deactivate |
| Trigger | User enters Account page <br/>User click the “탈퇴하기” |
| Main success scenario | 1. Click “탈퇴하기”<br/>    1.1. user see the warning message about deactivation<br/>    1.2. user check the checkbox “동의합니다”<br/>    1.3. deactivation success. |
| Extensions (error scenarios) | user check the “동의합니다” , but deactivation failure. |
| Variations (alternative scenarios) | 3. User scroll the list horizontally<br/>3.1 The list remains same |

## Story #2: Home Page

## Story #2-1 : Scroll event list

### User story

`As a` user,

`I can` scroll event list,

`so that` I can see all events held on today

### User Acceptance Criteria

`Scenario` Event items should be scrolled in the list.

`Given` that I am at the Home screen and there is no modal on the screen,

`when` I scroll the event items in the list,

`then` the events items move upward/downward as I scrolled and I should see all the events held on today.

### Use case

| Goal | User wants to see all events held on today |
| --- | --- |
| Primary actor | All user |
| Scope | Home page |
| Level | User |
| Precondition | User is at the Home Screen with no modal opened |
| Success end | All event items move as user intended |
| Failure end | Event items don’t move / Some events are missing  |
| Trigger | User enters into Home page |
| Main success scenario | 1. User enters into Home page <br/> 2. Home page presents event list <br/> 3. User scrolls the list <br/> 4. All event items move upward/downward  |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | 3. User scroll the list horizontally <br/> 3.1 The list remains same |

## Story #2-2 : See detailed event information

### User story

`As a` user, 

`I can` touch an event item in event list,

`so that` I can see the detail event information

### User Acceptance Criteria

`Scenario` Detail information of event should be shown with modal

`Given` that I am at the Home screen, there is no modal on the screen and there is at least one event in the event list,

`when` I touch an event item,

`then` a modal showing detail information of the event should be opened

### Use case

| Goal | User wishes to see a detail information about an event |
| --- | --- |
| Primary actor | All user |
| Scope | Home page |
| Level | User |
| Precondition | User is at the Home Screen with no modal opened
There is at least one event in event list |
| Success end | Modal appears and contains right information |
| Failure end | Modal doesn’t appear / contains wrong information |
| Trigger | User touches an event item |
| Main success scenario | 1. User enters into Home page <br/> 2. Home page presents event list <br/> 3. User touches an event item <br/> 4. Modal is opened with detail information of the event |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | 3. User touches nudge item <br/> 3.1. Item is not touchable, nothing happens |

## Story #2-3: Change the category between ‘Festival’ and ‘Academic’

### User story

`As a` user,

`I can` touch the category tap,

`so that` the subscreen changes and I can see the events categorized as festival/academic

### User Acceptance Criteria

`Scenario` Event list should be changed into the selected category

`Given` that I am at the Home screen and there is no modal on the screen,

`when` I touch the category tap,

`then` I should see the event list categorized as I intended

### Use case

| Goal | User wishes to see the other event category |
| --- | --- |
| Primary actor | All user |
| Scope | Home page |
| Level | User |
| Precondition | User is at the Home Screen with no modal opened |
| Success end | Event list changes into the selected category |
| Failure end | Event list dont’s changes into the selected category |
| Trigger | User touches the category tab |
| Main success scenario | 1. User enters into Home page <br/> 2. Home page presents event list<br/>3. User touches the category tab<br/>4. Event list changes into the selected category |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | 3. User touches the present category<br/>3.1 The event list stays the same. |

## Story #2-4 : Change the sorting

### User story

`As a` user

`I can` touch the drop-down list for sorting

`so that` I can see the rearranged event list

### User Acceptance Criteria

`Scenario` All event items should be sorted as I intended

`Given` that I am at the Home screen and there is no modal on the screen,

`when` I touch the drop-down list and change the sorting,

`then` I should see the event list presenting the event items re-sorted as I intendeds

### Use case

| Goal | User wishes to sort the events in other way |
| --- | --- |
| Primary actor | All user |
| Scope | Home page |
| Level | User |
| Precondition | User is at the Home Screen with no modal opened |
| Success end | Event items are re-sorted as user wished |
| Failure end | Event items are sorted same/worng sorted |
| Trigger | User touches the drop-down list for sorting |
| Main success scenario | 1. User enters into Home page<br/>2. Home page presents event list<br/>3. User touches the drop-down list<br/>4. User changes the sorting method<br/>5. Event list re-sorts the all event items |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | 4. User touches the present sorting method<br/>4.1 Event list stays the same. |

## Story #2-5 : Change the date

### User story

`As a` user, 

`I can` change the date,

`so that` I can see the events held on that day

### User Acceptance Criteria

`Scenario` Event list should be re-presented to show all events held on the choosen day

`Given` that I am at the Home screen and there is no modal on the screen,

`when` I touch the Canlendar Icon and change the date,

`then` Home page should re-present with the events held on that day

### Use case

| Goal | User wished to see events held on a specific day |
| --- | --- |
| Primary actor | All user |
| Scope | Home page |
| Level | User |
| Precondition | User is at the Home Screen with no modal opened |
| Success end | Home page shows new day and events |
| Failure end | Home page shows same/wrong day and events |
| Trigger | User touches Calendar Icon |
| Main success scenario | 1. User enters into Home page<br/>2. Home page presents event list and Calendar<br/>3. User touches Calendar Icon or date item<br/>3.1 Datepicker modal is opened when user touched Calendar Icon<br/>3.2 User selects a date on modal<br/>4. Home page re-present event list and Calendar matching that day |
| Extensions (error scenarios) | 3.2a. Choosen date is too past or future<br/>3.2a.1 Home page re-presents with no error and shows nudge item |
| Variations (alternative scenarios) | 3. User select today<br/>3.1 Home page remains same |

## Story #2-6: Use the feature ‘personalized recommendation’

### User story

`As a` user,

`I can` touch a button for ‘personalized recommendation’,

`so that` I can see 5 events interesting me the most

### User Acceptance Criteria

`Scenario` Personally recommended 5 events should be shown with modal

`Given` that I am at the Home screen and there is no modal on the screen,

`when` I touch a button for ‘personalized recommendation’,

`then` modal should open and recommend 5 events that interest me

### Use case

| Goal | User wished to be recommended some interesting events only for him/her |
| --- | --- |
| Primary actor | All user |
| Scope | Home page |
| Level | User |
| Precondition | User is at the Home Screen with no modal opened |
| Success end | Modal appears and contains personalized events |
| Failure end | Modal doesn’t appears / contains not personalized events |
| Trigger | User touches a button for personalized recommendation |
| Main success scenario | 1. User enters into Home page<br/>2. Home page presents event list<br/>3. User touches a personalized recommendation button<br/>4. Modal is opened with 5 events personalized for the user |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | - |

## Story #3: **List View & Search**

## Story **#3-1: Display in List View**

### User story

`As a` student eager to participate some events,

`I can` scroll down the event list,

`so that` I can see all events in the near future with the most liked being shown top.

### User Acceptance Criteria

`Scenario` Event items should be scrolled in the list.

`Given` that I am at the List view page with (default) filter settings. 

`when` I scroll the event items in the list,

`then` the events should be arranged in such a way that when you scroll, they move either upward or downward on your screen, allowing you to see all the filtered events in the order of likes they have received.

### Use case

| Goal | User wants to see present events and events in the near future |
| --- | --- |
| Primary actor | All user |
| Scope | List view page |
| Level | User |
| Precondition | Signed in user in list view in (default) filter settings. |
| Success end | All events are listed in  |
| Failure end | Event items don’t move / Some events are missing  |
| Trigger | User enters into List view page |
| Main success scenario | 1. User enters into list view page<br/>2. List view page presents event list filtered out accordingly<br/>3. User scrolls the list<br/>4. All event items move upward/downward <br/>5. Given the user is SNU student, post button is not visible.<br/>6. Given the user is an event manager, post button visible.<br/>7. Given event1 has 300 likes and event2 has 400 likes, event2 has the priority in list view.<br/>8. event1and event2 have same number of likes, the event that takes place earlier has the priority in list view. |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | 1. User scroll the list horizontally (Stays the same).<br/>2. Group users click the post button to post events.<br/>3. Users click individual events to view in detail.<br/>4. Users select filters to filter out events. |

## Story **#3-2: Filtering in List View**

### User story

`As a` student interested in participating the most popular events held next Tuesday,

`I can` designate the date and the minimum number of likes,

`so that` I can see the events held in that particular day and with minimum number of likes.

### User Acceptance Criteria

`Scenario` User selects the date and the min/maximum number of likes/comments/favorites to filter out events of interest.

`Given` that user is at the List view page with default filter settings. 

`when` either choose the date and the minimum/maximum value of like/comments/favorites and press the apply/cancel button.,

`then` the events should be adequately displayed following the applied filters if user applies and when user cancels previous list view is maintained.

### Use case

| Goal | User wants to filter out events with minimum/maximum number of likes/comments/favorites that takes place on a certain day. |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | List view page |
| Level | User |
| Precondition | Signed in user in list view presses filter button. |
| Success end | Filter is successfully applied and the user is redirected to list view displaying the events filtered out correctly. |
| Failure end | Event items are not filtered out accordingly. |
| Trigger | 1. User presses the “apply” button after choosing the criteria. <br/>2. User presses the “cancel” button to return to previous settings.  |
| Main success scenario | 1. User enters into list view page and presses the filter button<br/>2. Pop-up appears where user can select the date and the minimum/maximum number of likes/comments/favorites.<br/>3. User applies/cancels the filter settings.<br/>4. User is redirected to list view page with the settings applied. |
| Extensions (error scenarios) | 1. User puts invalid values (other than unsigned integer numbers) to the maximum/minimum field.<br/>1.1 When user presses “apply”, it warns the user that only numbers are valid inputs and is not applied.<br/>1.2. When user presses “cancel”. User returns to previous list view. |
| Variations (alternative scenarios) | - |

## Story **#3-3: Searching Events in List View**

### User story

`As a` student interested in band-related events,

`I can` search “band” in the search bar,

`so that` I can see all events which contain the search word in its title or description.

### User Acceptance Criteria

`Scenario` User types in search words in the search bar and relevant events are listed.

`Given` that the user isat the List view page with (default) filter settings. 

`when` the user inputs search word of interest,

`then` in list view, only the events that match the user's search word in either their titles or descriptions, and also meet the previously applied filters, will be shown.

### Use case

| Goal | User wants to search events that contains the search word and satisfies the previously set filters. |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | List view page |
| Level | User |
| Precondition | Signed in user in list view with certain filter settings. |
| Success end | Events that contain the search word in either their titles or descriptions are shown in list view. |
| Failure end | 1. Event items that do not contain the search words appear. <br/>2. Filters are not applied. |
| Trigger | User enters search word in search bar. |
| Main success scenario | 1. User enters into list view page with certain filter options.<br/>2. User writes down search words into the search bar.<br/>3. User is redirected to a list view page that holds events that contains the search word in either their titles or descriptions.<br/>4. Among the selected events, the event with most like appear at top. |
| Extensions (error scenarios) | 1. User inputs search word that is too long(≥50) or too short (≤1).<br/>1.1 User is warned with a message that user can only search for under 50 letters and over 1 letter.<br/>2. User types invalid search keywords such as special keys (eg., ! % @ #) and only whitespaces.<br/>2.1. User is warned with a message that special keys and strings consisted of only whitespaces are invalid.<br/>3. User inputs search word that is not contained in any of the events.<br/>3.1 User is redirected to a empty list view page with a message “No such Events.” |
| Variations (alternative scenarios) | 1. User enters more than one word inside with blank space.<br/>1.1 Blank spaces are allowed, but we view the search word as whole. |

## Story **#3-4: Viewing Events in Detail**

### User story

`As a` student interested in “snu autumn festival”,

`I can` click the event from list view,

`so that` I can see the events in detail with uploaded information and comment sections.

### User Acceptance Criteria

`Scenario` User clicks the specific event from the list view and scrolls down to see the details and comments.

`Given` that user is at the list view page. 

`when` the user clicks a specific event of interest,

`then` the user is redirected to a detail view showing the event descriptions, likes, favorites, and comments. 

### Use case

| Goal | User wants to view the specific event and its comments. |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | List View, Detail View |
| Level | User |
| Precondition | Signed in user in list view. |
| Success end | The user is redirected to a detail view showing the event descriptions, likes, favorites, and comments. |
| Failure end | Event description is not displayed, comments, likes and favorites are not updated. |
| Trigger | User clicks the specific event. |
| Main success scenario | 1. User enters into list view page with certain filter options or search words.<br/>2. User clicks the event of interest and is redirected to the detail view of the event.<br/>3. The detail page shows the title, post date, post owner, post general-tag, post tag, content section, TP of events, report button, comment section, like button.<br/>4. Comment section should include the user’s nickname |
| Extensions (error scenarios) | 1. Post is erased at the time when the user clicks.<br/>1.1 The user is redirected to “Post is Deleted, Try again” page |
| Variations (alternative scenarios) | 1. User presses like, favorite, report button or leaves/likes/deletes comment. |

## Story **#3-5: Press Likes, Favorites in Detailed View**

### User story

`As a` student interested in “snu autumn festival”,

`I can` add the event to my favorites or also press the like button,

`so that` I can file a list of interesting events or receive personalized recommendations based on them.

### User Acceptance Criteria

`Scenario` User presses the favorite or like button.

`Given` that user is at detailed view page,

`when` the user presses the favorites button,

`then` the user sends the event to its favorites page, and the button icon is filled with color to notify that the user has pressed the button. The number of favorites for the user is also incremented by one. 

The scenario for pressing the like button on an event is similar, but instead of sending the event to the user’s favorites page, the event is stored in the internal database under the user’s interests section. Again, the number of likes for the event increases by one.

### Use case

| Goal | User wants to file to its favorite list of events or recommend to others by pressing the like button. |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | Detail View |
| Level | User |
| Precondition | Signed in user in detail view without the button being switched “on”. |
| Success end | The number of likes and favorites are updated and are filled with color to notify that the user has already pressed the button. |
| Failure end | Icon does not change, numbers do not change. |
| Trigger | User clicks the like/favorites button. |
| Main success scenario | 1. User clicks the like/favorites button.<br/>2. Like/favorites button is filled with color to denote that the user has now liked/added to favorites. <br/>3. The numbers next to the buttons are updated.<br/>4. DB is updated so that it keeps track of user’s likes/favorites. |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | - |

## Story **#3-6: Undo likes, Erase from Favorites in Detailed View**

### User story

`As a` student no longer interested in “snu autumn festival”,

`I can`  press the like or favorites button once more,

`so that` erase the event from my favorites list or can also undo likes.

### User Acceptance Criteria

`Scenario` User clicks favorite or like button previously “turned on” to erase from the favorites list or undo likes.

`Given` that the user is at detail view page and it has either liked/added to favorites,

`when` the user clicks the like/favorites button,

`then` the user erases the event from its favorites/undo likes, and the button icon is unfilled with color to notify that the user has not liked or added to its favorites. The numbers are decremented by 1.

### Use case

| Goal | User wants to file to its favorite list of events or recommend to others by pressing the like button. |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | Detail View |
| Level | User |
| Precondition | Signed in user in detail view without the button being switched “on”. |
| Success end | The number of likes and favorites are updated and are filled with color to notify that the user has already pressed the button. |
| Failure end | Icon does not change, numbers do not change. |
| Trigger | User clicks the like/favorites button. |
| Main success scenario | 1. User clicks the like/favorites button.<br/>2. Like/favorites button filled with color is now turned “off” and changes to unfilled state to denote that the user has not liked or added to the favorites.<br/>3. The numbers next to the buttons are updated.<br/>4. DB is updated so that it keeps track of user’s likes/favorites. |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | - |

## Story **#3-7: Post Comments**

### User story

`As a` student interested in “snu autumn festival” and willing to express new ideas to the committee,

`I can`  write comments,

`so that` I can share my opinion.

### User Acceptance Criteria

`Scenario` User adds comments in the comment section and posts.

`Given` that the user is at detail view page,

`when` the user writes a message and hits the post button,

`then` the comment section is updated with the written comment, displaying the message and the nickname of the user. Number of comments are updated.

### Use case

| Goal | User wants to express its opinion by adding a comment.  |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | Detail View |
| Level | User |
| Precondition | Signed in user in detail view. |
| Success end | The comment section is updated with the written comment, displaying the message and the nickname of the user |
| Failure end | Comment messages do not appear. Nicknames do not appear correctly. Comments are not displayed in chronological order. Number of comments are not updated properly.  |
| Trigger | User writes comment and hits the post button. |
| Main success scenario | 1. User writes comment and hits the post button.<br/>2. Comment is properly stored in DB.<br/>3. Posted comments are updated and appear in chronological order.<br/>4. Number of comments are updated and correctly displayed. |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | - |

## Story **#3-8: Report Event**

### User story

`As a` student who finds an event irrelevant of the SNU community,

`I can`  report the event,

`so that` I can make the posted event be erased.

### User Acceptance Criteria

`Scenario` User reports the posted event with message.

`Given` that the user is at detail view page,

`when` the user hits the report button,

`then` the pop-up for report message appears where user can submit the report case being warned that abusive reports can lead to restrictions. When user hits the post button, report is filed. 

### Use case

| Goal | User wants report the event posted. |
| --- | --- |
| Primary actor | All user (SNU students + Event managers) |
| Scope | Detail View |
| Level | User |
| Precondition | Signed in user in detail view. |
| Success end | The report with message is filed to the DB where the manager can judge the legitimacy of the post.  |
| Failure end | Reports are not properly filed. |
| Trigger | User hits the report button. |
| Main success scenario | 1. User hits the report button.<br/>2. Comment is properly stored in DB.<br/>3. The pop-up where user can fill out the report message appears.<br/>4. The user is warned that abusing the report system can lead to limited usage of the application.<br/>5. User writes fills out the section.<br/>6. Report is successfully filed to the DB.<br/>7. User is notified that the report has been filed. |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | - |

## Story **#3-9: Post New Event**

### User story

`As an` event manager who wants to post the new “violin recital” event,

`I can`  post the event,

`so that` I can notify the users that such event is scheduled in detail.

### User Acceptance Criteria

`Scenario` Event manager posts the event indicating TPO and details.

`Given` that the user is at list view page,

`when` the user hits the post button,

`then` the user is redirected to a post view where the user can add TPO, details, and photos (if necessary).

### Use case

| Goal | User wants to post new event. |
| --- | --- |
| Primary actor | Event Mangers (Group Members) |
| Scope | List View, Post View |
| Level | User |
| Precondition | Signed in event manager user in list view. |
| Success end | The post is successfully stored into the DB. Other users can view the details of the event and can be found in list view.  |
| Failure end | Events are not properly posted. List views do not show the updated event.  |
| Trigger | Event manager hits the visible “post” icon from list view.  |
| Main success scenario | 1. User (event manager) hits the “post” icon from list view.<br/>2. User is redirected to a post view.<br/>3. User fills up the essential information (event name, organization, start/end dates, place, hours, descriptions)<br/>4. When selecting the date, the user can press the date icon and the calendar drop-down appears where the user can select the date.<br/>5. User can add photos if necessary by clicking the “attach photos”. The user will be able to select photos from its local “gallery”.<br/>6. User hits the post button and is sent to the DB.<br/>7. All users can find the event in list view, detail view, and home page.  |
| Extensions (error scenarios) | 1. User (event manager) does not fill in the designated “essential informations” and hits the post button.<br/>1.1 User is warned that it must add the missing information to complete posting the event and does not post the event.<br/>2. The photo to upload is invalid (not supported file extensions)<br/>2.1 User is warned that it must add photos with the following file extensions (png, jpg, jpeg, HEIC, etc.) |
| Variations (alternative scenarios) | - |

## Story #4: Favorites

### User story

`As a` user,

`I can` see a list of my favorite events,

`so that` I can revisit them or get recommendations for similar events.

### User Acceptance Criteria

`Scenario` The user presses the “favorite” button next to the event.

`Given` that the user is on the detailed view for an event, 

`when` the user presses the “즐겨찾기” button,

`then` the user will show up on the “favorites” list. 

### Use case

| Goal | User wants to add the event to the favorites list. |
| --- | --- |
| Primary actor | All users and groups |
| Scope | Detailed page for the event |
| Level | User |
| Precondition | User is signed in and at the detailed page for an event. |
| Success end | The event shows up on the “favorites” page.  |
| Failure end | The event is not listed on the “favorites” page. |
| Trigger | The user presses the “즐겨찾기” button. |
| Main success scenario | 1. The user presses the “즐겨찾기” button for the event.<br/>2. In the database, the user’s list of favorites is updated and shows up on the favorites page. |
| Extensions (error scenarios) | - |
| Variations (alternative scenarios) | - |

## Story **#5: Settings**

## Story #5-1: Change the settings

### User story

`As a` student eager to change the settings,

`I can` scroll down and click setting lists,

`so that` I can change all settings possible in page.

### User Acceptance Criteria

`Scenario` user should move to setting detail page

`Given`  that i am at the settings page

`when` i touch the settings tap,

`then` i move to detailed settings page

### Use case

| Goal | User wants to change the settings |
| --- | --- |
| Primary actor | All user |
| Scope | Settings page |
| Level | User |
| Precondition | User is at the Setting Screen with no modal opened |
| Success end | user can scroll the settings page and when clicked, user can move to settings detail page |
| Failure end | user cannot scroll down. <br/> user cannot move to settings detail page. |
| Trigger | User enters Settings page<br/>User click the settings detail. |
| Main success scenario | 1. Click “내 계정”<br/>1.1. move to account page<br/>2. alarm settings toggle on/off<br/>3. Click “서비스 이용약관”<br/>3.1. Show “서비스 이용약관”<br/>4. Click “개인정보처리방침”<br/>4.1. Show “개인정보처리방침”<br/>5. Click “문의하기”<br/>5.1. Show “문의하기”<br/>6. Click “로그아웃”<br/>6.1. User should see the message “로그아웃하시겠습니까”<br/>6.2. User Click “로그아웃”<br/>6.3. User log out |
| Extensions (error scenarios) | user cannot move to detailed settings page <br/> user cannot scroll down the settings  |
| Variations (alternative scenarios) | 3. User scroll the list horizontally<br/>3.1 The list remains same |

## Story #5-2: Change user preferences

### User story

`As a` student eager to change my preferences,

`I can` scroll down and toggle various settings on the account page,

`so that` I can customize all available options.

### User Acceptance Criteria

`Scenario` user preferences should be seen and changed

`Given` that the user is at the account settings page

`when` user clicks a button on the page,

`then` the option for personal information tracking should be turned on/off, or the “관심사” dropdown should be changed

### Use case

| Goal | User wants to change the account settings |
| --- | --- |
| Primary actor | All user |
| Scope | Account Settings page |
| Level | User |
| Precondition | User is at the Account Setting Screen with no modal opened |
| Success end | user can scroll the account settings page and when clicked<br/>user can change the account settings |
| Failure end | user cannot scroll down<br/>user cannot change the settings |
| Trigger | User enters Settings page <br/>User click the setting change button. |
| Main success scenario | 1. Change the “관심사”<br/>2. “앱이 추적을 요청하도록 허용” toggle on/off |
| Extensions (error scenarios) | user cannot change the settings<br/>user cannot scroll down the settings  |
| Variations (alternative scenarios) | 3. User scroll the list horizontally<br/>3.1 The list remains same |

## Non-functional Requirements

- Response latency: All recommendations should happen within 3 seconds. This standard was established based on a usability study that analyzed the correlation between mobile landing page speed and bounce rate probability. (reference: [https://www.thinkwithgoogle.com/marketing-strategies/app-and-mobile/mobile-page-speed-new-industry-benchmarks/](https://www.thinkwithgoogle.com/marketing-strategies/app-and-mobile/mobile-page-speed-new-industry-benchmarks/))
- Scalability: at any time, at most 60,000 SNU affiliates are expected to be logged into the service.

## User Interface Requirements

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/ec24ab8f-76d0-4b28-806a-ef42ec23e29d)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/09468f3b-ab05-42f1-9231-514285aa82e2)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/0b0f3c89-7691-4115-aff4-ba6e52d04149)

![image](https://github.com/snuhcs-course/swpp-2023-project-team-14/assets/69232608/0471706b-ea42-4b1f-b4ee-ec4c214e522a)

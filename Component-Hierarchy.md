Tyrello Component Hierarchy
======
Functional Component Hierarchy
------
* `Root`
  * `App`
    * `NavBar` _(only to be used for Session form)_
    * `ToolBar`
    * `MainPage`

NavBar
------
* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`

Session
------
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login'
  * State: `errors.login`
* 'SignUpFormContainer' + 'SignUpForm'
  * Route: `/#/signup/`
  * State: `errors.signup`

ToolBar
------
* `ToolBarContainer`
  * Components:
    * `ProfilePicture`
      * State: `session[:currentUser].img_url`
    * `BoardsButtonContainer` + `BoardButton`
      * State: `session[currentUser].boards` + `session[currentUser.board_shares`

Boards
------
* `BoardIndexContainer` + `BoardIndex`
* `SharedBoardIndexContainer` + `SharedBoardIndex`
* `EditBoardNameContainer` + `EditBoardForm`
_Not sure whether these should be 2 separate containers. Shared board index would have be able to update independently of currentUser---e.g. if another user adds currentUser to a board, it will show on currentUsers shared board index_
  * Route: `/#/:userId/boards`
  * State: `session[:current_user].boards` + `session[currentUser.board_shares`
  * Components:
    * `BoardIndexItem`
    * `BoardFormContainer` + `BoardForm`
    * State: `boards[:id]`

Board Show
------
* `ListIndexContainer` + `ListIndex`
  * Route: `/#/:userId/boards/:boardId` (for shared boards: `/#/:authorId/boards/:boardId`)
  * State: `boards[:id].lists` + lists[:id].cards
  * Components: 
    * `MemberSearchIndexContainer`
      * `MemberSearchIndex`
        * `MemberSearchItem`
    * `CurrentMembersIndex`
        * `CurrentMembersItem`
    * `ListItemContainer`
    * `AddListFormContainer` + `AddListForm`
_'ListItems' would just be CardItems so is it necessary to have a CardIndexContainer??_
      * `CardIndexContainer` + `CardIndex`
        * `CardIndexItem` + `CardFormContainer` 

Card Detail (Modal on Board Show page)
------
* `CardDetailContainer`
  * Route: `/#/:userId/boards/:boardId/:cardId`
_Something about these doesn't roots doesnt seem right but also seems strange to NOT have a nested route here because of the linear change of ownership: user ==> board ==> list ==> card_
  * State: `card[:id]` + `comments[:id]`
  * Components:
    * `DueDateForm` + `AddCommentForm` + `CommentIndexContainer` + `CommentIndex`
      * `CommentIndexItem`

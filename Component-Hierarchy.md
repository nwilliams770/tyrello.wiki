Tyrello Component Hierarchy
======
Functional Component Hierarchy
------
* `Root`
  * `App`
    * `NavBar` (only to be used for Session form)
    * `MainPage`
    * `SideBar`

NavBar
------
* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`

Session
------
* `SessionFormContainer` + `SessionForm`

Board
------
* `BoardIndexContainer` + `BoardIndex`
  * Components:
    * `BoardIndexItem` + `NewBoardButton`
      * `NewBoardForm` (rendered upon NewBoardButton click)
* `ListIndexContainer` + `ListIndex`
  * Components:
    * `ListIndexItem` (e.g. card) + `AddCardButton`
      * `NewCardForm` (optional) (rendered upon AddCardButton click as a ListIndexItem)

Card Show
------
* `CardShowContainer`
  * `CardForm` (incl buttons to AddMembers and ShareBoard)

ToolBar
------
* `ToolBarContainer` + `ToolbarButtons` 
    * Components:
      * `ShareBoardForm`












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
      * `NewCardForm` (rendered upon AddCardButton click as a ListIndexItem)

ToolBar
------
* `ToolBarContainer` + `ToolbarButtons` 
    * (potential) `ToolBarSearchForm`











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
* `ToolBarContainer` + `ToolbarButtons` 
    * (potential) `ToolBarSearchForm`









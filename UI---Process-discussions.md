**Flow**
* Initial setup, login screens
  * _first time only, or when user signs out_
  * Sign in / User ID
  * Select / search for organisation
  * Select from available questionnaires
* LANDING PAGE 
  * _after initial login, arrive here_
  * shows list of individual surveys - for each item, symbol indicates whether synced or not, also show latest timestamp
    * Slum UID: YYMMDD_<houseNo>_<nameOfSlum>_<city>
    * once synced, item label (referred by UID remains, data gets deleted from local storage)
    * have filters/sorting options
  * add a new questionnaire icon
  * sync with database icon
  * clicking on a synced survey, fetches the data from server and stores it temporarily on local storage up until next sync/ or till the session is active
  * menu button > options to switch organisation / different q'nnaire within same org., or sign out...
* REVIEW PAGE
  * required item alerts / summary
  * save & return button
  * sync now button (also saves)
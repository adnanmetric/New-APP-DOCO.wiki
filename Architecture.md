# Language 
Kotlin 

# Pattern

  `MVVM` is used in this application for the logical implementation 

There is 3 class in this flow `ViewModel` class `Repository` Class & `Remote`  class 

in the `ViewModel` class  we just get the data that we need in the UI, In the `Repository` class we write all the logic of data which comes from `Remote` in which raw data comes from `Firebase` or `API`...

## Hilt 
 `Hilt`  is also part of the Pattern in which we define all the singleton variables and functions of the application eg `FireStore`, `FirebaseStorage`, `FirebaseAuth`, and `Retrofit`   declarations


# Classes 

Base classes concepts are used in this application for code reusability in `Activities` or `Fragments` all `Activities` s inherit from `BaseActivity` and `Fragments` from `BaseFragment` and further more if some functions are common in 3 or 4 Fragments a separate Base class is created for those fragments i.e  `BaseTransaction`  for `AddIncome` , `AddExpense` and `AddWithdrawal`   
 
## Activities 

There are only two activities used in the whole application one is `CredentialsActivity` and the other one is `MainActivity`
under _CredentialsActivity_ all the navigations of credentials are controlled in this activity and all other main navigations are controlled under `MainActivity` both activities are extended from `BaseActivity` 

### BaseActivity 

in `BaseActivity`  `FirebaseAuth` and `FirebaseFirestore` are injected and  `FirebaseUser` is initialized in `onCreate` 

### CredentialsActivity 

  `CredentialsActivityViewModel` are initialized in this and set status bar Color White  

### MainActivity 

`FormulasViewModel` and `MainActivityViewModel` are initialized  and the action bar is defined in the activity with the navigation controller 

an array of ids are defined in this activity `fullScreens` which contains ids of navigations that need to be full screens in which we didn't need the first Title  instead we need a back button 

`PurchasesUpdatedListener` is implemented to check the status of user plane type from google playstore 

`getAllData` called using `MainviewModel`  and in observe of the data call `settAllData` of formulas view model to calculate  all the formulas of the dashboard screen 

`FCM` topic also subscribe in `MainActivity`

 `checkUserSubscriptionAvailableTime` function defined in `MainActivity` the purpose of this function is to check if a user is in a free trial or beta user and its time is over so put the user in free `Plane type` 

`giveFreeTrailToUser`  from `mainviewModel` gives a free trial of 14 days if the user didn't use any free trial before 

the navigation graph of this activity is `main_navigation` and the starting fragment of the navigation is `mainScreenFragment`

## Fragments 

 All the screens and use-cases are defined inside Fragments using `Navigation-Component`  

### BaseFragment 

`MixpanelAPI`  injected in `BaseFragment` to post mixpanel event from every child fragment 

`FirebaseUser` is initialized  in this fragment to access from every child fragment 

`sendMixPanelEvents` is a function in `BaseFragment` to send events from every child fragment it takes two arguments  one is the event name and the other one is Inline-CallBack which Return `JSONObject` and it consists of 1 parameter of `JSONObject` it is used for  additional data to add in the event from child fragment 

`addAppFlyerEvent` is a function in `BaseFragment` to send `Firebase` & `AppFlyer` events both are defined in this function because the behavior of both events is the same. It takes an argument of the event name. 
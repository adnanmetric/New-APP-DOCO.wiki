# Hilt 

Inside  `di` `MainModule` and `ActivityModule` are defined  in `MainModule` all the singleton  functions which depend on _Application Context_  are defined and in `ActivityModule` all the functions defined depend on the _Activity Context_

### MainModule 

following functions are defined in `MainModule` 

*  provide `MixPanel`  Instance 
*  provide `Repository`  Instance 
*  provide `AppBarConfigrations`  
*  provide `DataStore`  instance
*  provide `FirebaseAuth`  instance
*  provide `FireStore`  instance
*  provide `FireStorage`  instance
*  provide `Retrofit`  instance
*  provide `ApiService` instance for `Retrofit`
*  provide `Gson` instance for `Retrofit`
*  provide `HttpLoggingInterceptor` instance for `Retrofit`
*  provide `OkHttpClient` instance for `Retrofit`
*  provide `AuthorizationInterceptor` instance for `Retrofit`
*  provide `OAuth2Authenticator` instance for `Retrofit`


### ActivityModule 

following functions are defined in `ActivityModule` 

*  provide `DashBoardBindin`   
*  provide `ViewAllFragmentBinding`  

# AppRepository 

All the business  logics are defined in the `AppRepository` Class Three Classes are injected in `AppRepository` constructor 
`DataStoreManager`  `RemoteData`, and  `ApiService` 

the following functions are defined in `AppRepository`

* **`getUserDataLive`**   this function called from `ViewModel` which take an argument of `Inline-function` as callback with a parameter of `UserModel` to update `UserModel` of `viewModel` in  _real-time_  whenever the user data update in `FireStore` the callback will be invoking  

*  **`getUserDataOnce`**  this function takes an argument of `Inline-function` as a callback with a parameter of `UserModel` which will provide the `UserModel` just once it will not invoke the call back on user data update in `Firestore` 

* **`saveUserInFireStore`** this function takes two arguments one is `UserModel` to save in `FireStore` and another one is  an Interface of `CallBackFireStore`  to invoke success or failure 

* **`getReceivable`**  this function takes an argument of `Inline-function` as a callback with a parameter of `String` which will invoke  `TotalRecivables` in String form with a real-time update the callback will be invoked whenever any value of `Unpaid` _Revenue_ transactions updated in `Firestore`  

* **`getPayables`**  this function takes an argument of `Inline-function` as a callback with a parameter of `String` which will invoke  `TotalPayables` in String form with a real-time update the callback will be invoked whenever any value of `Unpaid` _Expense_ transactions updated in `Firestore`  

* **`getTotalMarketingEx`**  this function takes an argument of `Inline-function` as a callback with a parameter of `Float` which will invoke  `Total Marketing Expenses` in Float form with a real-time update the callback will be invoked whenever any value of `type of Marketing ` in _Expense_ transactions updated in `Firestore`   this is used in Activity Fragment in `PI Chart`

* **`getTotalOperEx`**  this function takes an argument of `Inline-function` as a callback with a parameter of `Float` which will invoke  `Total other expense expect Marketing Expenses` in Float form with a real-time update the callback will be invoked whenever any value of `type of other expect Marketing ` in  _Expense_ transactions updated in `Firestore`   this is used in Activity Fragment in `PI Chart`

* **`getTotalCostOfSale`**  this function takes an argument of `Inline-function` as a callback with a parameter of `Float` which will invoke  `Total Direct Expenses` in Float form with a real-time update the callback will be invoked whenever any value of `Direct Expenses ` in  _Revenue_ transactions updated in `Firestore`  this is used in Activity Fragment in `PI Chart`

* **`saveUserInDataStore`** this fuction take only one argument of `UserModel` and simply store it in `dataStore` Through `DataStoreManager`

* **`createUserWithEP`**  this function will create a user using firebase auth and it takes three arguments `email`, `password`, and `OnUserSignIn` Interface to invoke `success` with a  firebase user parameter  or `failure` with an `exception` 

* **`sendEmail`** this function takes 1 argument of raw data which is defined as `SendGridModel`  in the models class and its return  `Response<Void>` in success form. all the SendGrid emails are sent through this function from all over the application

* **`uploadPic`** this function take two arguments one is Pic `URI` and another one is `CallBackFireStoreStorage`  to invoke `success` with a  firebase Uri  or `failure` with an `exception` 

* **`deleteFromViewAll`** this function take two arguments one Key of the `Transaction` and another one is `CallBackFireStore`  to invoke `success` or `failure` with an `exception`  and this function is responsible to delete a transaction from `ALL_DATA` in `Firestore`

* **`addTransaction`** this function take two arguments one is `DataModel` to save transaction in `Firestore` `All_DATA` and another one is `CallBackFireStore`  to invoke `success` or `failure` with an `exception`  and this function is responsible to save a transaction in `ALL_DATA` in `Firestore`

* **`getAllData`** this function takes an argument of `Inline-function` as a callback with a parameter of `DataModel` list to update `All Transaction` of `viewModel` in  _real-time_  whenever any `Transaction` update in `FireStore` the callback will be invoking  

* **`updatePlan`** this function take two arguments one is `PlaneType` to change user plane type in `Firestore` `User` and another one is `CallBackFireStore`  to invoke `success` or `failure` with an `exception`  

* **`updateTransaction`** this function take two arguments one is `DataModel` to update transaction in `Firestore` `All_DATA` and another one is `CallBackFireStore`  to invoke `success` or `failure` with an `exception`  and this function is responsible to update a transaction in `ALL_DATA` in `Firestore` 

* **`getPromoCodes`** this function take two arguments of `inline-functions` one callback of success with a parameter of the `PromoCodes` list  and another one is a failure callback with an exception parameter

* **`updateUserPromo`**  this function is responsible to give a free trial to the user based on the promo code it takes 2 arguments one is `PromoModel` and another one is `CallBackFireStore`  to invoke `success` or `failure` with an `exception`

* **`giveUserFreeTrail`**  this function is responsible to give a free trial to the user based on the `BetaUser` model it takes 2 arguments one is `BetaUser` and another one is `CallBackFireStore`  to invoke `success` or `failure` with an `exception`


* **`getMaintenance`** this function takes an argument of `Inline-function` as a callback with a parameter of `Boolean` this function is used to know if the system is under maintenance or not if the system is under maintenance  then has to prevent the user to navigate to the main screen 


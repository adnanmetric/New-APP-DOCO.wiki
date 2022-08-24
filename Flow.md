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

* **`getReceivable`**  this function takes an argument of `Inline-function` as a callback with a parameter of `String` which will invoke  `TotalRecivables` in String form with a real-time update the callback will be invoked whenever any value of Unpaid Revenue transactions updated in `Firestore`  

* **`getPayables`**  this function takes an argument of `Inline-function` as a callback with a parameter of `String` which will invoke  `TotalPayables` in String form with a real-time update the callback will be invoked whenever any value of Unpaid Expense transactions updated in `Firestore` 
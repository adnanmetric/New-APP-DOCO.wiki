# Hilt 

Inside  `di` `MainModule` and `ActivityModule` are defined  in `MainModule` all the singleton  functions which depend on _Application Context_  are defined and in `ActivityModule` all the functions defined depend on the _Activity Context_

## MainModule 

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




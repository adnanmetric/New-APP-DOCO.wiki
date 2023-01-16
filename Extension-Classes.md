This page will define the use of extension class in our app

## ContextExtension
This is an extension class for the Android Kotlin programming language. It contains following 
functions: `isNetworkAvailable()`, `transactionsAdapterCallBac()`, `showDialog()`, `setUpFilterDialog()`, `startNewActivityFinish()`, `startNewActivity()`, 
`openBrowser()`, `openWhatsApp()`, `sendImageDownloadedNotification()`, `dismissKeyboard()`, `generateNotificationFreeTrial()`, `showSuccessAnim()`, and 
`addLottie()`. 

#### isNetworkAvailable()
`isNetworkAvailable()` is a function that extends the Context class and is used to check if the device has an active internet connection. It does this by getting the system service for connectivity and checking the `activeNetworkInfo` property. If it is not null and is connected, it returns true, otherwise it returns false.

#### transactionsAdapterCallBac()

`transactionsAdapterCallBac()` is a function that extends the `BaseFragmentMain` class and takes an optional parameter `callBack` of type `((dataModel: DataModel, key: String) -> Unit)`. It returns an object of type `CallBackItemViewAllData`, which is an interface that contains three methods:

`markAsPaid(key: String, model: DataModel)`: This method takes in a key and model and displays a dialog box to mark it as paid.<br/>
`showDocument(url: String)`: This method takes in a `url` and shows a dialog box to display the document.<br/>
`onNodeClick(dataModel: DataModel, key: String)`: This method takes in a `dataModel` and key and navigates to different fragments based on the type of `dataModel`.<br/>

The `transactionsAdapterCallBac()` function is used to handle callbacks from an adapter used to display transactions in the app. Depending on the type of transaction, it navigates to different fragments and passes along the appropriate data in a bundle. If a callback is provided as a parameter, it is invoked with the `dataModel` and key as arguments.
This page will define the use of extension class in our app

## ContextExtension
This is an extension class for the Android Kotlin programming language. It contains following 
functions: `isNetworkAvailable()`, `transactionsAdapterCallBac()`, `showDialog()`, `setUpFilterDialog()`, `startNewActivityFinish()`, `startNewActivity()`, 
`openBrowser()`, `openWhatsApp()`, `sendImageDownloadedNotification()`, `dismissKeyboard()`, `generateNotificationFreeTrial()`, `showSuccessAnim()`, and 
`addLottie()`. 

#### isNetworkAvailable
`isNetworkAvailable()` is a function that extends the Context class and is used to check if the device has an active internet connection. It does this by getting the system service for connectivity and checking the `activeNetworkInfo` property. If it is not null and is connected, it returns true, otherwise it returns false.

#### transactionsAdapterCallBac

`transactionsAdapterCallBac()` is a function that extends the `BaseFragmentMain` class and takes an optional parameter `callBack` of type `((dataModel: DataModel, key: String) -> Unit)`. It returns an object of type `CallBackItemViewAllData`, which is an interface that contains three methods:

`markAsPaid(key: String, model: DataModel)`: This method takes in a key and model and displays a dialog box to mark it as paid.<br/>
`showDocument(url: String)`: This method takes in a `url` and shows a dialog box to display the document.<br/>
`onNodeClick(dataModel: DataModel, key: String)`: This method takes in a `dataModel` and key and navigates to different fragments based on the type of `dataModel`.<br/>

The `transactionsAdapterCallBac()` function is used to handle callbacks from an adapter used to display transactions in the app. Depending on the type of transaction, it navigates to different fragments and passes along the appropriate data in a bundle. If a callback is provided as a parameter, it is invoked with the `dataModel` and key as arguments.

#### showDialog
This is a function that extends the `BaseFragmentMain` class and takes two parameters: `imgUrl` and `imgUri`. The function creates a Dialog object and sets its layout to `custom_layout` which is defined in the layout folder. 

Then the function checks if `imgUri` is not null, if it is not it assigns the value of `imgUri` to uri else it assigns the value of imgUrl to uri. Then it uses the Picasso library to load the image from the url or uri into the ImageView and set some placeholder and error image.

The function then shows the dialog by calling dialog.show(). It is used to display an image in a dialog box, and it can take either a URL or a Uri as an input. The image is loaded using the Picasso library, which handles loading and caching the image for efficient memory usage.

#### setUpFilterDialog

This method sets up a filter dialog using a `BottomSheetDialog`. The layout for the dialog is inflated using R.layout.dialog_filter and the dialog is given a transparent background. The dialog is also set to be non-cancelable, so it cannot be dismissed by clicking outside of it.

It sets up a dropdown list for transaction type, and depending on the user's plan type, it will show different options in the list. If the user's plan type is 'Free', it will show a limited set of options, otherwise it will show all options.
It also sets up a listener for when the user selects a date range and sets the `filteredDate` variable accordingly.
sets up a listener for `expenseTypeInput` and when a certain transaction type is selected it will show or hide `expenseTypeInput`.
It also sets up an adapter for the `etTransactionType`, `etSelectDate`, and `expenseTypeInput` dropdown list.

This method should be called to set up the filter dialog and its associated elements in the fragment.



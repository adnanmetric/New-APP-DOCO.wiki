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

#### startNewActivityFinish

This method is used to start a new activity and finish the current activity. It takes in one parameter, a class , which represents the class of the new activity to be started. The method creates a new intent with the current activity as the context and the class of the new activity passed in as the target. It then starts the new activity using this intent and finishes the current activity.

#### startNewActivity

This method creates a new intent with the current activity as the context and the class of the new activity passed in as the target. It then starts the new activity using this intent.

#### openBrowser

his method is used to open a website in the device's default browser. It takes in one parameter, a `url` of type `String`, which represents the URL of the website to be opened. The method creates a new intent with action set to `Intent.ACTION_VIEW` and the `url` passed in as the data. It then starts the activity using this intent, which opens the website in the device's default browser

#### openWhatsApp

This method is used to open WhatsApp and start a chat with a specific number. It takes in one parameter, a number of type String, which represents the phone number to start a chat with. The method creates a URL with the phone number passed in, then creates a new intent with action set to `Intent.ACTION_VIEW` and the URL as the data. It then starts the activity using this intent, which opens WhatsApp and starts a chat with the specified number. The method also handle any exception that might occur while opening WhatsApp.

#### sendImageDownloadedNotification

This method is used to send a notification to the user after an image has been downloaded. It takes in two parameters:<br/>

* `fileName of type String`, which represents the name of the downloaded image.
* `chooser of type Intent`, which represents the intent to be used when the user taps on the notification.<br/><br/>

The method creates a `PendingIntent` using the chooser intent and sets it as the content intent of the notification. It also sets the title, text and icon of the notification. It also checks the android version and sets the notification icon and color accordingly. It also creates a notification channel if the android version is Oreo or above. It also saves the notification in the `viewModel`.


#### dismissKeyboard

This method is used to dismiss the keyboard. It gets an instance of the `InputMethodManager` and gets the window token of the current focus. If the window token is not null, it uses the `InputMethodManager` instance to hide the keyboard.

#### generateNotificationFreeTrial

This method is used to generate a notification for free trial. it takes in three parameters:

* `title of type String`, which represents the title of the notification.
* `message of type String`, which represents the message of the notification.
* `key of type String`, which is an optional parameter, it is not used in the method. <br/>

The method creates a `PendingIntent` using the `NavDeepLinkBuilder` class, which takes the context, the target activity, the navigation graph and the destination as parameters. It then sets the title, text, and icon of the notification. It also sets the notification color and priority. It also creates a notification channel if the android version is Oreo or above.

#### showSuccessAnim

This method is used to show a success animation. it takes no parameters. It uses the `visible()` method to make the view (`lottiAnimation`) visible, and the `playAnimation()` method to start the animation. It is important to note that this method is intended to be used in `MainActivity` because it refers to a binding variable binding which is only available in `MainActivity`.


#### addLottie

This method is used to add an animator listener to a Lottie animation view. The method attaches an anonymous class implementing the `Animator.AnimatorListener` interface, to the Lottie animation view. The listener overrides the `onAnimationEnd` method and sets the animation view to be invisible and paused when the animation ends.
It's important to note that this method assumes that the view `lottiAnimation` is a `LottieAnimationView` and that the binding variable is a variable used to bind the layout of the `MainActivity`.

## Extension 

This is a collection of extension functions for various classes such as `Toolbar`, `TextInputEditText`, `MaterialButton`, `EditText`, and `TextInputLayout`. These functions add additional functionality to the classes they extend.

#### setTitle1

This function is for `Toolbar`, This function sets the title of the Toolbar with the given label and textView. It also takes in arguments bundle, it uses data pattern with the args to build a valid URI, if the argument is not found the function will return

#### onTextChange

This function is for `TextInputEditText`: This function adds a `TextWatcher` to the `TextInputEditText` and calls the given function with the text of the view as the parameter whenever the text changes.

#### showDatePicker

This function is for `MaterialButton`: This function sets an `onClickListener` on the `MaterialButton` and it opens a `MaterialDatePicker` when clicked.

#### onTextChange 

This method is for `EditText`: This function adds a `TextWatcher` to the `EditText` and calls the given function with the text of the view as the parameter whenever the text changes. It can be used as an infix function.

#### onTextChange 

This method is for `TextView`: This function adds a `TextWatcher` to the `TextView` and calls the given function with the text of the view as the parameter whenever the text changes.

#### afterTextChange for EditText

This function adds a `TextWatcher` to the `EditText` and calls the given function with the Editable of the view as the parameter after text changes.

#### setErrorr

his function sets the error message on the `TextInputLayout` only if the text inside the `EditText` is empty and it returns true if the text is empty otherwise it returns false.

#### constraintsBuilder

`constraintsBuilder` is a variable that creates the calendar constraints for the `MaterialDatePicker` and it sets the constraints to only allow dates going backwards from the current date.

This code is a part of an Android application, which you mentioned as "Metric" an accounting app. These functions might be used to add functionality to the views in the app, specifically for managing and viewing expenses, incomes, withdraws and deposits.


## ReportsExtension

It is used to generate a PDF report for "Metric" app.

#### busnessName

`usnessName` which takes the business name of the user, replaces spaces with underscores, and converts it to uppercase. If the user's business name is not found, it defaults to "Metric_app_null".

#### pdfForGrowing for AddRevenueFragment

The `pdfForGrowing` function extends `AddRevenueFragment` it starts by accessing the `revenueViewModel` object and applies the following logic:

* It creates a string variable `dateTimeStr` which stores the date of the income in string format.
* A variable `businessReportId` which is a combination of the business name and the string "IN_" and the date of the income.
* It then clears the `listReport` list and adds several `ReportModel` objects containing information about the income report such as the type of report, the income ID, the business report ID, the date of the income, the number of orders received, the number of repeat customers, the income from the orders, and various expense related information such as direct expense, material charges, transport/delivery charges, commission charges, and other charges.
* It includes information about whether the amount has been paid, the time it was created, and what the income was for.
* It also takes an image file if provided and generates a report with the given name and image. <br/>

This function generates a PDF report for revenue in the "Metric" app, which includes various information about the income report and expense related information. The function is called on `AddRevenueFragment` class and it takes the help of `revenueViewModel` and `incomeDataModel` to get the data and also it takes image as a parameter which is optional.

#### pdfForGrowing for AddExpenseFragment

This function is used to generate PDF reports for expenses it extends the `AddExpenseFragment`, The `pdfForGrowing` function for the `AddExpenseFragment` class starts by creating a variable `dateTimeStr` which stores the date of the expense in string format. A variable `businessReportId` is created which is a combination of the business name and the string "IN_" and the date of the expense. It takes an image file if provided and generates a report with the given name and image.

#### pdfForGrowing for AddWDDepositFragment

This function for the `AddWDDepositFragment` class starts by creating a variable `dateTimeStr` which stores the date of the deposit in string format. A variable `businessReportId` is created which is a combination of the business name and the string "IN_" and the date of the deposit. It takes an image file if provided and generates a report with the given name and image.


In summary, these functions generate PDF reports for expenses, revenues, and deposits in the "Metric" app, which includes information such as the expense/revenue/deposit ID, the business report ID, the date of the expense/revenue/deposit, the amount, the type of expense/revenue/deposit, whether the amount has been paid, the time it was created, and the purpose of the expense/revenue/deposit. The function is called on `AddExpenseFragment`, `AddRevenueFragment`, and `AddWDDepositFragment` classes and it takes the help of `expenseViewModel`, `revenueViewModel`, `wdViewModel` to get the data and also it takes image as a parameter which is optional.


#### sendEmailWithPdf

An extension function for the `BaseFragmentMain` class, which is used to send an email with a PDF attachment in the "Metric" app. The function takes two parameters, a `dataModel` object, and a string `str`.

The function first checks if the user's plan type is "growing" by checking the value of `planType` against the constant `Constants.PLAN_TYPE_GROWING`. If the user's plan type is "growing", the function proceeds to check the value of `dataModel.type`. Depending on the value of `dataModel.type`, the function calls one of the following functions:

* If `dataModel.type` is `Constants.WITHDRAWAL_COLLECTION`, the function calls `deleteWithdrawal` and passes in the `dataModel` object and the string str + "_WD_".
* If `dataModel.type` is `Constants.EXPENSE_COLLECTION`, the function calls `deleteExpense` and passes in the `dataModel` object and the string str + "_exp".
* If `dataModel.type` is `Constants.REVENUE_COLLECTION`, the function calls `deleteRevenue` and passes in the `dataModel` object and the string str + "_exp".

#### deleteWithdrawal

This method is used to generate a pdf report of a withdrawal and delete it. It takes in two parameters, the D`ataModel` object which contains the withdrawal data and the `str` which is a string that is used to name the report. The method creates a list of `ReportModel` objects and populates it with the data from the `DataModel` object. It then calls the `generateReport(listWDReport, name)` method to create the pdf report, with the list of `ReportModel `objects and the name of the report being passed as parameters.


#### deleteExpense 

This method is used to generate a pdf report of an expense and delete it. It takes in two parameters, the `DataModel` object which contains the expense data and the `str` which is a string that is used to name the report. The method creates a list of `ReportModel` objects and populates it with the data from the `DataModel` object. It then calls the `generateReport(listExpReport, name)` method to create the pdf report, with the list of `ReportModel` objects and the name of the report being passed as parameters.

#### deleteRevenue

This method is used to generate a pdf report of a revenue and delete it. It takes in two parameters, the `DataModel` object which contains the revenue data and the `str` which is a string that is used to name the report. The method creates a list of `ReportModel` objects and populates it with the data from the `DataModel` object. It then calls the `generateReport(listReport, name)` method to create the pdf report, with the list of `ReportModel` objects and the name of the report being passed as parameters.

`generateReport(listReport, name)` is method which actually generate pdf report it is defined in `BaseFragmentMain`

## AddExpenseExtension 

It is an extension class for `AddExpenseFragment` it handle different functionalities like initialization of click listeners and radio buttons also validate the input fields 

#### initilizeRadioButtons

It initializes the radio buttons and adds listeners to them. It is used to handle the behavior when the user selects the radio button for "Yes" or "No" in the expense form.
The function first sets a listener for the "Yes" radio button, which, when selected, enables the user to enter a partial payment amount and displays the "From where was the amount paid" field. It also calculates the balance based on the total expense and the amount paid, and updates the UI accordingly.

The function also sets a listener for the "No" radio button, which, when selected, hides the "From where was the amount paid" field, clears any entered text, and updates the UI accordingly.

The function also removed the `TextWatchers` when the "No" button is selected, and handle the case when the expense is fully paid or partially paid.

#### setupDropDowns

This method is used to set up the dropdown menus in the `AddExpenseFragment`. It sets up the dropdown for the expense type using the `expenseTypeEdit`, `EditText`. When the user clicks on the `EditText`, it calls the `setOnClickListener` method which will show a list picker dialog with the options for expense types. The options are read from the `expense_type` array resource and are displayed in the dialog along with their icons. The user can select an option from the list and the selected option will be set as the text of the `expenseTypeEdit`, `EditText`. The `sectorNameInput` `ImageView` is used to indicate that the `EditText` is a dropdown by setting an end icon.


#### 
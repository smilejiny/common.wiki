# LiveData
-LiveData is an observable data holder class that is lifecycler-aware,one of the Android Architecture Components.
-You can use LivaData to enable your UI to update automatically when the data updates
-LiveData is observable,which means that an observer like an activity or an fragment can be notified when the data held by the LiveData object changes
-LiveData holds data;it is a wrapper that can be used with any data
-LiveData is lifecycle-aware,meaning that it only updates observers that are in an activie lifecycle state such as STARTED or RESUMED

## To add LiveData
-change the type of the data variables in viewModel to LiveData or MutableLiveData
MutableLiveData is a LiveData object whose value can be changed, MutableLiveData is generic class,so you need to specify the type of data that it holds.
- Tochange the value of the data held by the LiveData,use the setValue() method on the LiveData variable.
## To encapsulate LiveData
-the LiveData inside the ViewModel should be editable Outside the ViewModel, the LiveData should be readable.this can be implemented using a kotlin backing property
-A kotlin backing property allows you to return something from a getter other than the exact object 
-To encapsulate the LiveData use Private MutableLiveData inside the ViewModel and return a LiveData backing property outside the ViewMode

## Observable LiveData
-LiveData follows an observer pattern . the Observable' is the LiveData Object , and the observers are the methods in the UI controllers like fragments. whenever the data wrapped inside LiveData Changes the observer methods in the UI controllers are notified
-To make the LiveData observable attach an observer object to the Livedata reference in the observer (such as activities and fragments)using the observe() method
-this LiveData observer pattern can be used to communicate from the viewModel to the UI comtrollers
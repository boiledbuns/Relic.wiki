The Presentation layer contains the classes necessary for managing and displaying views to users. This layer is packaged by feature instead of layer because of the close relationship between the fragment, viewmodel and any additional view classes that constitute a feature. The main views for this application are `DisplayUser`, `DisplaySubs`, `DisplaySub`, and `DisplayPost` which as you might've guessed, display a user, subscribed subs, an individual sub, and post respectively. 

MVVM is the preferred presentation architecture for this app(*) so packages will often contain 3 primary files:
    1. Contract
    2. Fragment 
    3. Viewmodel

I've spent a bit of time debating whether or not contract files are really necessary for each package, but I've found them to help when I need to define data classes specific to each package and codify behavior. 

## Communication

Since we're using MVVM, the ViewModel doesn't need to interact or even be aware of the view. Instead, we expose data in the ViewModel we want to display through `LiveData` which Fragments will subscribe to. Viewmodels currently expose `LiveData`s directly using a common pattern

```kotlin
// this mutable livedata is used internally by the viewmodel
private val _userLiveData = MutableLiveData<UserModel>()

// expose the mutable livedata as livedata
public val userLiveData : LiveData<UserModel>()
```

## Fragment creation
I wasn't too satisfied with the way fragments were being created because there was a disconnect between the data that was passed into the fragment when created externally and the data that the fragment needs to extract from its `arguments` on `onCreate`. As a result, every fragment will have static `create` function with whatever params the fragment needs to function. It'll be in charge of creating the bundle and supplying it with the necessary data.

## ViewModel creation

Since our ViewModels declare dependencies, we need to inject them via Dagger. Constructor injection is preferred because it isolates the injection step outside of ViewModel itself and makes construction for testing much, much simpler. We do this by creating custom instances of `ViewModelProvider.Factory` in the fragment to inject the dependencies. This method is currently very rough and needs heavy boilerplate which I plan on tidying up and refining after the v1 release.

```kotlin
// using dagger to create the ViewModel with declared dependencies in our fragment
displayUserVM = ViewModelProviders.of(this, object : ViewModelProvider.Factory {
    override fun <T : ViewModel?> create(modelClass: Class<T>): T {
        return DaggerVMComponent.builder()
            .repoModule(RepoModule(context!!))
            .authModule(AuthModule(context!!))
            .utilModule(UtilModule(activity!!.application))
            .build()
            .getDisplayUserVM().create(username) as T
    }
}).get(DisplayUserVM::class.java)
```
Footnote
* MVI is new addition to the MV** family of presentation architectures. I'm interested in seeing how it'll develop, but I haven't had the time to read into it enough to say whether or not it'll be a good direction to pursue. Moreover, I've recently found that I've been making very slow progress because I've just been constantly refactoring, so there is no plan currently in place to migrate from MVVM in the first place.
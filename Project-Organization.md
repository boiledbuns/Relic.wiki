This project loosely follows "clean architecture" and organizes through layers (though not all packages listed below will represent a layer). 

The top level packages are as follows:
- **dagger** - Dagger modules and components
- **data** - Repository, Gateway, and Deserializer classes + DAO for interacting with room
- **domain** - Base model (User, Post, Subreddit, etc) and Exception classes
- **network** - Network Manager and Request classes used by Repository and Gateway classes
- **preference** - Preferences manager
- **[presentation](https://github.com/13ABEL/Relic/wiki/Presentation-architecture)** - Fragments, ViewModels, and custom views. This is where most of the "Android" stuff lives
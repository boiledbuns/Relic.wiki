There are four main components involved when we first open a fragment like the `DisplaySubFragment` to load all the data to be displayed to the user. I'll illustrate this (from a very high level) using the flow used to retrieve a set of posts for a subreddit

1. `Repository`
2. `Network Request Manager`
3. `Deserializer`
4. `Dao`

# 1. Repository

The repository class is the access point for the ViewModel. Since we're retrieving posts, we use the instance of the `PostRepo` in the repository class and call `retrievePosts(....)`. The method in the `PostRepo` will create values based on the endpoint for retrieving subreddit posts from reddit . It'll then pass it off to the `Network Manager` through its `processRequest(...)` method

# 2. Network Request Manager

Internally, the request manager will generate the actual `Request` object and add it to a `Volley` request queue. Once a response is received, the request method will return it to the Repository

# 3. Deserializer

The Repository will in turn pass the response from the server to the Deserializer class to handle it through a `parse(...)` method. The deserializer class parses the parse into data our application can understand (in this case `List<SubredditEntity>`). It returns it to the Repository. 

# 4. DAO

Since our application is designed to be offline first, we need to persist this data. We use room, which will automatically generate our DAO implementations for us. We just need to call the `insertPosts(...)` method on the DAO instance with the list of posts that we've deserialized to insert it into our database.


Our Repository also exposes another method called `getPosts(...) : LiveData<List<PostModel>` which will directly feed the locally persisted `PostModel`s and expose it to the ViewModel. The fragment binds to this earlier in the `bindViewModel` hook so that it can automatically receive and handle the event when the above steps occur and `PostModel`s are retrieved and then saved locally.

So basically:
1. Fragment binds to viewmodel livedata and observes it
2. Whenever any request is made to retrieve posts from the network, the fragment is notified of it after the results of the response are deserialized and inserted locally
3. The fragment is then responsible for displaying the data it receives to the user

This was the original and very naive design, but I now have a better oneI plan to implement after v1 milestone because I don't want to spend every single day redesigning as it's basically slowed feature development to a standstill. There's also a whole bunch of ugly code in the deserializer class as I've been experimenting with it alot, but again, it works right now and cleanup will have to wait until a bit later


# How to use the RaceRoom(R3E) API

We have integrated all explanation on how to use the R3E API inside the RaceRoom Marshal system. When you need a function from it, the system should tell you how to. But the explanation could also be helpful for people that don't use our system. Since the R3E API doesn't have any documentation, only the swagger-ui, we have added it to our wiki.

You can access the API by adding `/swagger-ui/` to your R3E server URL e.g. `http://i.p.a.d.r.e.s.s:port/swagger-ui/`. You now get a list of all API functions. Every function shows you all the requests `[POST, GET, DELETE]` that are possible.
<p align="center"><img src="https://user-images.githubusercontent.com/21161009/166929558-e2165fa2-5d9c-4e70-887d-f25dd44c5981.png" alt="" /></p>

## Dedi function
The main function to get started with the API is called **dedi**. Here (change your url) `/swagger-ui/#!/dedi/ListServersRequest`, `/dedi/` **_without the {ProcessId}_**, you can retrieve all information about the server and its processes with the `GET` request. By pressing the _Try it out!_ button you can see what the requested URL, response body, response code and response headers are.

For most of the functions you need a ProcessId. You can find these inside the response body of the main **dedi** `GET` request mentioned above. Search in the response for `"GameSetting": { "Id": 123456,` _123456 is the example we use_. This is the `ProcessId` you need. Note that this is only 1 of your ProcessIDs. If you have multiple servers running. You need to scroll down to find the other IDs.

With this `ProcessId` you can start using the `GET` **/dedi/{ProcessId}** API function. Where the `{ProcessId}` should be replaced by the actual `ProcessId`, e.g. **/dedi/123456** when [calling the API](#calling-the-api). When using the swagger-ui the parameter ProcessId is being set by the input field that shows up. _Try it out!_

## Calling the API
We have made a basic <i><a href="https://github.com/">`r3eAPIcall.php`</a></i> that does the same as you did previous on the `swagger-ui`. When all details are filled in correctly. The response you get, would also be the same as that of the response body in swagger-ui. Congrats, you have made your first call to the API!

Now it's just as simple as adding a `ProcessId` you found, to the `$url` variable, save. And the output changes to all information, like online players and settings of that specific process. Note that the online players aren't displayed by name but by `UserId`. To retrieve the usernames, we need another R3E util. For this script you need to check our <i><a href="https://github.com/">`something.php`</a></i> file.
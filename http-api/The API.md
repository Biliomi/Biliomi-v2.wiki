Biliomi has a http based api available for querying and updating Biliomi's data.

## How
### Endpoints
There are a LOT of endpoints, Check the `application.wadl` file in the download package to see which are available
and how to use them.

### Data model
*I haven't gotten around to documenting this yet, but feel free to play around.*

*For the TypeScript users there's a generated interface file `Biliomi.ts` in the download package.*<br>
*The smart guys out there might be able to match the interfaces in `Biliomi.ts` to element-tags in the `aplication.wadl`... hint.... hint...*

### Authentication
You need proper authentication in order to be able to use the api.<br>
*I (Juraji) strongly recommend using SSL if you are going to make the panel available on the internet. But I don't need to tell you that... Right?!*

You can add api users via the console. Type `/help` in Biliomi's console and check the commands starting with "/api".<br>
*Note that you can only add Twitch users known by Biliomi and either channel owners or moderators.*<br>
*Upon adding a api user, you will be asked to enter a password for that specific user, this password is for them (or you) to log in to the panel.*

**Initial Authentication**

Authenticate on the api sending a POST request to the `/auth/login` enpoints with a `RestAuthorizationRequest` json object as body.
If there's an error authenticating Biliomi will return a `RestAuthorizationResponse` object containing the error message.
If all goes well Biliomi will return a `RestAuthorizationResponse` object containing an authorization token, a refresh token and the message "Login OK".<br>
Put the authorization token in the HTTP `Authorization` header with any request to the api. Store the refresh token in a SAFE location,
away from the world.<br>
*Note that the authorization token lasts for a limited time (1 hour).*<br>
*Note that the refresh token lasts for a less limited time (30 days).*<br>
*Biliomi will respond with error code 400 when your authorization token is invalid, this means you'll have to refresh your token or authenticate again.*<br>

**Refreshing a token**

POST the refresh token, received by authentication or a previous refresh, wrapped in a `RestRefreshTokenRequest`.
If the refresh token is (still) valid Biliomi will respond with a `RestAuthorizationResponse` containing a new set of tokens.<br>
Rinse and repeat...

**The `/api/events` endpoint**

The `/api/events` endpoint (just this one, not it's children) is an [EventSource](https://developer.mozilla.org/nl/docs/Web/API/EventSource) endpoint.<br>
Since the standard implementation of EventSource does not support HTTP headers, authorization is slightly different, in order to guarantee your token staying safe on SSL connections.

Get a "short lived token" by performing a GET request on `/api/events/token`, like you would do on any other endpoint.<br>
Biliomi will respond with a `RestAuthorizationResponse` containing a random token that will be valid within the next 10 seconds after creation.<br>
Now create the EventSource on the `/api/events` endpoint and append the token as query parameter "token", f.e. `http://localhost:30000/api/events?token=XXXXXXXXXXXXXXXXXXXX`.<br>
*Be sure to connect the EventSource as soon as possible after retrieving the short lived token, it is after all short lived.*<br>
*As soon as the EventSource connects the short lived token will expire.*<br>
*Once connected a token is no longer needed for the EventSource, since it is a streaming connection.*

## Lists
GET endpoints without parameters (id `restGetEntities` in application.wadl) support sorting, filtering and limiting output.<br>
*Feel free to mix and match these query parameters to get the result just as you like it.*

### Limiting
Supply the `limit` query parameter with an integer value to limit the list length returned by Biliomi.

> Example:<br>
> 
> Lets's say we want limit the output to 50 users.
> ```text
> http://localhost:30000/api/core/users?limit=50
> ```

### Sorting
The `sort` query parameter accepts a JSON array of RestSortDirective.<br>
*Biliomi will apply the directives in order of appearance.*<br>
*Make sure to encode the query parameter proper, according to HTTP 1.1 spec.*

```text
RestSortDirective spec:
{
    Property: The dot-separated property path of the desired property.
    Descending: Boolean should this value be sorted descending (defaults to false).
}
```

> Example:<br>
> 
> Lets's say we want to sort a list of User objects by user group name ascending alphabetically then by amount of points descending.
>
> ```javascript
> var sortArray = [
>   {
>       Property: "UserGroup.Name",
>       Descending: false
>   },
>   {
>       Property: "Points",
>       Descending: true
>   }
> ]
> ```
> Then serialized and appended to the endpoint it should look something like:
> ```text
> http://localhost:30000/api/core/users?sort=%5B%7B%22Property%22:%22Username%22,%22Descending%22:false%7D%7B%22Property%22:%22Points%22,%22Descending%22:true%7D%5D
> ```



### Filtering
The `filter` query parameter accepts a JSON array of RestFilterDirective or a [query**](https://github.com/Juraji/Biliomi/wiki/API-Queries).<br>
*Biliomi will apply the directives in order of appearance.*<br>
*Make sure to encode the query parameter proper, according to HTTP 1.1 spec.*

```text
RestFilterDirective spec:
{
    Property: The dot-separated property path of the desired property.
    Operator: The operator to apply.
        Supported operators are: EQUALS, CONTAINS, LESSER_THAN or GREATER_THAN.
    Value: The value to filter against
        Supported types boolean, integer, array, string, date as ISO8601 string or enum as string.
    Negative: Negate this filter.
    OrPrevious: Boolean use as OR-type filter against previous filters, false will apply as AND-type. (defaults to false).
}
```

> Example:<br>
> 
> Lets's say we want to filter users by username containing "abc" and user is moderator or points is not less than a million.
>
> ```javascript
> var filterArray = [
>   {
>       Property: "Username",
>       Operator: "CONTAINS",
>       Value: "abc",
>       Negative: false,
>       OrPrevious: false // The first filter does not have a previous, so this value does nothing
>   },
>   {
>       Property: "Moderator",
>       Operator: "EQUALS",
>       Value: true,
>       Negative: false,
>       OrPrevious: false
>   },
>   {
>       Property: "Points",
>       Operator: "LESSER_THAN",
>       Value: 1000000,
>       Negative: true,
>       OrPrevious: true
>   }
> ]
> ```
> Then serialized and appended to the endpoint it should look something like:
> ```text
> http://localhost:30000/api/core/users?filter=%5B%7B%0D%0A%20%20%20%20Property%3A%20%22Username%22%2C%0D%0A%20%20%20%20Operator%3A%20%22CONTAINS%22%2C%0D%0A%20%20%20%20Value%3A%20%22abc%22%2C%0D%0A%20%20%20%20Negative%3A%20false%2C%0D%0A%20%20%20%20OrPrevious%3A%20false%0D%0A%7D%2C%0D%0A%7B%0D%0A%20%20%20%20Property%3A%20%22Moderator%22%2C%0D%0A%20%20%20%20Operator%3A%20%22EQUALS%22%2C%0D%0A%20%20%20%20Value%3A%20true%2C%0D%0A%20%20%20%20Negative%3A%20false%2C%0D%0A%20%20%20%20OrPrevious%3A%20false%0D%0A%7D%2C%0D%0A%7B%0D%0A%20%20%20%20Property%3A%20%22Points%22%2C%0D%0A%20%20%20%20Operator%3A%20%22LESSER_THAN%22%2C%0D%0A%20%20%20%20Value%3A%201000000%2C%0D%0A%20%20%20%20Negative%3A%20true%2C%0D%0A%20%20%20%20OrPrevious%3A%20true%0D%0A%7D%5D
> or with a query http://localhost:30000/api/core/users?filter=Username%20~%20abc%20and%20Moderator%20=%20true%20or%20Points%20!<%201000000
> ```

Now just for fun, let's add all of these together:
```text
http://localhost:30000/api/core/users?limit=50&sort=%5B%7B%22Property%22:%22Username%22,%22Descending%22:false%7D%7B%22Property%22:%22Points%22,%22Descending%22:true%7D%5D&filter=%5B%7B%0D%0A%20%20%20%20Property%3A%20%22Username%22%2C%0D%0A%20%20%20%20Operator%3A%20%22CONTAINS%22%2C%0D%0A%20%20%20%20Value%3A%20%22abc%22%2C%0D%0A%20%20%20%20Negative%3A%20false%2C%0D%0A%20%20%20%20OrPrevious%3A%20false%0D%0A%7D%2C%0D%0A%7B%0D%0A%20%20%20%20Property%3A%20%22Moderator%22%2C%0D%0A%20%20%20%20Operator%3A%20%22EQUALS%22%2C%0D%0A%20%20%20%20Value%3A%20true%2C%0D%0A%20%20%20%20Negative%3A%20false%2C%0D%0A%20%20%20%20OrPrevious%3A%20false%0D%0A%7D%2C%0D%0A%7B%0D%0A%20%20%20%20Property%3A%20%22Points%22%2C%0D%0A%20%20%20%20Operator%3A%20%22LESSER_THAN%22%2C%0D%0A%20%20%20%20Value%3A%201000000%2C%0D%0A%20%20%20%20Negative%3A%20true%2C%0D%0A%20%20%20%20OrPrevious%3A%20true%0D%0A%7D%5D
```
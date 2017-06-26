The following example shows how a typical operation is handled in an [RHeactor application](./). You can find the test case for it [here](https://github.com/RHeactorJS/server/blob/master/features/NameChange.feature).

## Diagram

This diagram explains the data flow:

![Deep Dive](./uploads/deep-dive.png)

## 1. Discover login endpoint

> :information_source: Note that the only *hardcoded* API URI is `https://api.networhk.net/api` in the example. All other URIs are discovered throught links.

### Frontend

The login endpoint needs to be discovered:

    GET https://api.networhk.net/api
    < HTTP/1.1 200 OK
    < Content-Type: application/vnd.resourceful-humans.networhk.v2+json; charset=utf-8
    
```json
{
    "$context": "https://github.com/RHeactorJS/models#Index",
    "$contextVersion": 1,
    "$links": [
        …,
        {
            "$context": "https://github.com/RHeactorJS/models#Link",
            "$contextVersion": 1,
            "subject": "https://tools.ietf.org/html/rfc7519",
            "href": "https://api.networhk.net/api/login",
            "rel": "login"
        },
        …
    ]
}
```

The response is a `https://github.com/RHeactorJS/models#Index` (typed via `$context`), and we use its `fromJSON()` method to turn the response into an instance of `Index`.

```javascript
import {Index} from 'models'

const index = Index.fromJSON(res.body)
```

Now we can look for the link, that we need to log-in:


```javascript
index.$links.filter(l => l.rel === 'login')
```

In [`web-app`](https://github.com/RHeactorJS/web-app#readme) the [`GenericApiService`](https://github.com/RHeactorJS/web-app/blob/master/js/services/generic.js) implements all neccessary method to handle this automatically, together with the [`JSONLD`](https://github.com/RHeactorJS/web-app/blob/master/js/util/jsonld.js) helper.

It needs to be instantiated with the proper context

```javascript
new GenericAPIService($http, APIService, JsonWebToken.$context)
```

and can then discover links via by relation or context.

```javascript
this.apiService.index().then(index => this.create(JSONLD.getRelLink('login', index), {email, password}))
```

### Server

The listing of available endpoints is described via the [`jsonld`](https://github.com/RHeactorJS/server/blob/master/src/api/jsonld.js) helper in the [express configuration](https://github.com/RHeactorJS/server/blob/master/src/config/jsonld.js):


```javascript
import {JsonWebToken, Link} from 'models'
import {JSONLD} from '../api/jsonld'
import {URIValue, URIValueType} from 'value-objects'

const jsonld = new JSONLD()
const apiBase = 'https://api.networhk.net/api/'
jsonld.addIndexLink(new Link(new URIValue(apiBase + '/login'), JsonWebToken.$context, false, 'login'))
```

which is returned as a JSON string using the `toJSON()` method of the [`Index`](https://github.com/RHeactorJS/models/blob/master/src/apiindex.js) model. An instance of `Index` is returned by the `jsonld` helper's `index()` method.

## 2. Login

*In order to change their name, a valid token is required, which is returned by the login endpoint.*

### Frontend

When we send our credentials to the URL

    curl 'https://api.networhk.net/api/login' \
    -H 'Content-Type: application/vnd.resourceful-humans.networhk.v2+json; charset=UTF-8' \
    -H 'Accept: application/vnd.resourceful-humans.networhk.v2+json' \
    --data-binary '{"email":"alex@example.com","password":"secret"}'

we receive a [JSONWebToken](https://jwt.io) in the response

    < HTTP/1.1 201 Created
    < Content-Type: application/vnd.resourceful-humans.networhk.v2+json; charset=utf-8

```json
{
    "$context": "https://tools.ietf.org/html/rfc7519",
    "$contextVersion": 2,
    "$links": […],
    "token": "eyJhb…"
}
```

which we parse into a `JsonWebToken` instance:

```javascript
import {JsonWebToken} from 'models'

const token = JsonWebToken.fromJSON(res.body.token, res.body.links)
```

### Server

The login request is handled in the [login API route](https://github.com/RHeactorJS/server/blob/master/src/api/route/login.js) of `server`.

First the provided input data (email and password) is validated with [Hapi Joi](https://github.com/hapijs/joi).

```javascript
import {EmailValue} from 'value-objects'
import {ValidationFailedError} from '@rheactorjs/errors'
import Joi from 'joi'

let schema = Joi.object().keys({
  email: Joi.string().email().lowercase().required(),
  password: Joi.string().required().min(8).trim()
})
return Joi.validate(req.body, schema, {stripUnknown: true}, (err, data) => {
    if (err) {
      throw new ValidationFailedError('Invalid data', data, err)
    }
}
```

If the validation fails, a [`ValidationFailedError`](https://github.com/RHeactorJS/errors/blob/master/src/validation-failed.js) is thrown, which is converted to the proper HTTP response with [`sendHttpProblem()`](https://github.com/RHeactorJS/server/blob/master/src/api/send-http-problem.js).

The string for the email address is converted into an instance of the [`EmailValue`](https://github.com/RHeactorJS/value-objects/blob/master/src/email.js) from the [`value-objects`](https://github.com/RHeactorJS/value-objects) package. Using value objects to express types is very common in our codebase.

```javascript
return userRepository.getByEmail(new EmailValue(data.email))
```

The [`UserRepository`](https://github.com/RHeactorJS/server/blob/master/src/repository/user-repository.js) extends the [`AggregateRepository`](https://github.com/RHeactorJS/event-store/blob/master/src/aggregate-repository.js) of the [`event-store`](https://github.com/RHeactorJS/event-store) package.

It maintains a secondary index via an [`AggregateIndex`](https://github.com/RHeactorJS/event-store/blob/master/src/aggregate-index.js) to ensure that email addresses are unique. The index is also used to find a user by email.

If the email exists in the index, the `AggregateRepository` will load all events for the entity from the [`EventStore`](https://github.com/RHeactorJS/event-store/blob/master/src/event-store.js), which is simply a [Redis list](https://redis.io/topics/data-types#lists) containing stringified [`ModelEvents`](https://github.com/RHeactorJS/event-store/blob/master/src/model-event.js).

The events will be used to create an instance of [`UserModel`](https://github.com/RHeactorJS/server/blob/master/src/model/user.js) using the `aggregate()` method of the `AggregateRepository`'s and the `applyEvent()` method of `UserModel`.

The password is hashed and compared to the found user. If it matches, a JsonWebToken is generated (signed using the private key of the instance, which is loaded on application start into the config object).

The token is returned as a JSON string using the `toJSON()` method of the [`JsonWebToken`](https://github.com/RHeactorJS/models/blob/master/src/jsonwebtoken.js) model.

The instance of the jsonld helper is used to add links to the token.

The instance of the  [`jsonld`](https://github.com/RHeactorJS/server/blob/master/src/api/jsonld.js) is used to add links to the token, which have been defined in the [express configuration](https://github.com/RHeactorJS/server/blob/master/src/config/jsonld.js).

```javascript
jwt.sign(
  {},
  config.get('private_key'),
  {
    algorithm: 'RS256',
    issuer: 'login',
    subject: jsonld.createId(User.$context, user.aggregateId()).toString(),
    expiresIn: config.get('token_lifetime')
  }
)
.then(token => res.status(201).send(new JsonWebToken(token, jsonld.createLinks(JsonWebToken.$context, token))))
```

## 2. Fetch current user profile

> :information_source: Note that we need to fetch the profile first in order to know the latest version of this entity.

### Frontend

We use the token the fetch our profile. The token contained the URL to retrieve it in its payload:

```json
{
  "iat": 1490963272,
  "exp": 1491568072,
  "iss": "login",
  "sub": "https://api.networhk.net/api/user/8"
}
```

We take the `sub` and GET it, providing the token string in the `Authorization` header.

    POST 'https://api.networhk.net/api/user/8'
    > Authorization: Bearer eyJhb…'
    > Accept: application/vnd.resourceful-humans.networhk.v2+json
    < HTTP/1.1 200 OK
    < Content-Type: application/vnd.resourceful-humans.networhk.v2+json; charset=utf-8


```json
{
    "$context": "https://github.com/RHeactorJS/models#User",
    "$contextVersion": 2,
    "$links": [
        …,
        {
            "$context": "https://github.com/RHeactorJS/models#Link",
            "$contextVersion": 1,
            "subject": "https://github.com/RHeactorJS/models#User",
            "href": "https://api.networhk.net/api/user/8/lastname",
            "rel": "update-lastname"
        },
        …
    ],
    "$id": "https://api.networhk.net/api/user/8",
    …,
    "$version": 30,
    "email": "alex@example.com",
    "firstname": "Alex",
    "lastname": "Doe",
    …
}
```

The response can be parsed into a `User` instance:

```javascript
import {User} from 'models'

const user = User.fromJSON(res.body)
```

### Server

Bearer tokens are handled via passport, this is set up in the [express configuration](https://github.com/RHeactorJS/server/blob/master/src/config/express/express-config.js) of `server`.

The [implementation for verifiying the tokens](https://github.com/RHeactorJS/server/blob/master/src/config/express/token-bearer-strategy.js) provides the *numerical* id of the authenticated user in the `req.user` property in all express routes that use it, like in the [`src/api/route/user.js`](https://github.com/RHeactorJS/server/blob/master/src/api/route/user.js):

```javascript
app.get('/api/user/:id', tokenAuth, (req, res) => Promise
  .try(() => {
    if (req.params.id !== req.user) {
      // Admins can fetch all users
      return verifySuperUser(req, userRepo)
    }
  })
  .then(() => userRepo.getById(req.params.id))
  .then(user => res.send(transformer(user)))
  .catch(sendHttpProblem.bind(null, res))
)
```

The user entity (a [`UserModel`](https://github.com/RHeactorJS/server/blob/master/src/model/user.js)) is fetched via the [`UserRepository`](https://github.com/RHeactorJS/server/blob/master/src/repository/user-repository.js)'s `getById()` method, and transformed to a instance of [`User`](https://github.com/RHeactorJS/models/blob/master/src/user.js) from the [`models`](https://github.com/RHeactorJS/models#readme) via [`userTransformer()`](https://github.com/RHeactorJS/server/blob/master/src/api/transformer.js). 

Because Express is configured to send JSON data, it will call the `toJSON()` method of `User` before sending it to the client.

> :information_source: Note the for checking access we compare the *request user id* from the path with the *authenticated user id* from the token. If they don't match (and the authenticated user does not have super user privileges), the request will be denied with a [`AccessDeniedError`](https://github.com/RHeactorJS/errors/blob/master/src/access-denied.js).

## 3. Update the name

We look for the `update-lastname` in the profiles `$links` and update it:

    PUT https://api.networhk.net/api/user/8/lastname
    > Authorization: Bearer eyJhb…
    > Content-Type: application/vnd.resourceful-humans.networhk.v2+json; charset=UTF-8
    > Accept: application/vnd.resourceful-humans.networhk.v2+json
    > If-Match: 30
    > 
    > {"value":"Doe"}
    < HTTP/1.1 204 No Content

> :information_source: Note that we need to pass the `$version` of the user model as the `If-Match` header. If we have *seen* an outdated version of the entity, the request will be rejected:

    PUT https://api.networhk.net/api/user/8/lastname
    > …
    > If-Match: 29
    < HTTP/1.1 409 Conflict
    < Content-Type: application/vnd.resourceful-humans.networhk.v2+json; charset=utf-8
```json
{
    "$context": "https://www.ietf.org/id/draft-ietf-appsawg-http-problem-01.txt",
    "$contextVersion": 1,
    "type": "https://github.com/RHeactor/nucleus/wiki/HttpProblem#409?title=ConflictError&detail=ConflictError%3A%20UserModel%20%228%22%20has%20been%20modified.%20Your%20version%20is%2029%20our%20version%20is%20030",
    "title": "ConflictError",
    "status": 409,
    "detail": "ConflictError: UserModel \"8\" has been modified. Your version is 29 our version is 30"
}
```

### Server

After verifiying that the user is editing their own profile, the [implementation for the lastname update](https://github.com/RHeactorJS/server/blob/master/src/api/route/profile.js#L110) compares the version provided by the client to the version from the database with [`checkVersion()`](https://github.com/RHeactorJS/server/blob/master/src/api/check-version.js). If they don't match, the request will be denied with a [`ConflictError`](https://github.com/RHeactorJS/errors/blob/master/src/conflict.js).

At this point the API layer has all neccessary information to construct an [`UpdateUserPropertyCommand`](https://github.com/RHeactorJS/server/blob/master/src/command/user/update-property.js). 

```javascript
// user is the UserModel of the user to update
// property is 'lastname'
// value is 'Doe'
// author is the UserModel of the authenticated user
cmd = new UpdateUserPropertyCommand(user, property, value, author)
```

Which is published on the [backend's event emitter](https://github.com/RHeactorJS/server/blob/master/src/services/emitter.js) where the event is processed.

In the [server configuration](https://github.com/RHeactorJS/server/blob/master/src/config/command-handler.js) commands are tied to handlers. These handlers are the concrete implementation and know how to process a command. This architecture allows for resusing the code for different interfaces. For many API endpoints there is a [command line interface call](https://github.com/RHeactorJS/server/tree/master/src/console-command). These console commands also construct the instance of a certain command and pass it to the emitter.

Commands also document (through code), which state changes can happen in the application because they are all implemented by command handlers.

The command handlers receive the command they have been registered for and additional dependencies, like repositories.

The [handler for updating user properties](https://github.com/RHeactorJS/server/blob/master/src/command-handler/repository/user/update-property.js) looks (simplified) like this:

```javascript
export default {
  command: UpdateUserPropertyCommand,
  handler: (userRepo, cmd) => {
    switch (cmd.property) {
      …,
      case 'lastname':
        return repository.persistEvent(cmd.user.setLastname(cmd.value, cmd.author))
    }
  }
}
```

It calls the `setLastname()` method of the [`UserModel`](https://github.com/RHeactorJS/server/blob/master/src/model/user.js) (which extends [`AggregateRoot`](https://github.com/RHeactorJS/event-store/blob/master/src/aggregate-root.js)) and stores the resulting event in the user repository.

```javascript
// simplified version
setLastname (lastname, author) {
  this.lastname = value
  this.updated() // See AggregateRoot.updated()
  return new ModelEvent(
    this.aggregateId(), // 8
    UserPropertyChangedEvent, 
    {property: 'lastname', value}, // value: 'Doe'
    this.updatedAt(), // Date
    author.aggregateId() // 8, because the user is updating themselves
  )
}
```

> :warning: Note that the user model is modified in place. This behaviour [has been deprecated](https://github.com/RHeactorJS/event-store#mutable-aggregates-have-been-deprecated).

The resulting event is a [`ModelEvent`](https://github.com/RHeactorJS/event-store/blob/master/src/model-event.js) which contains the data neccessary to express the state change of the user and information about when it happend and who was the author of the change.

The [`UserRepository`](https://github.com/RHeactorJS/server/blob/master/src/repository/user-repository.js) appends the serialized event to the list of events for the user. This list of events is managed by its [`EventStore`](https://github.com/RHeactorJS/event-store/blob/master/src/event-store.js) which uses [Redis lists](https://redis.io/topics/data-types#lists) to store the events. 

> :information-source: The order in which the events are inserted is the authorative source for the entites version.

When loading the entity the next time, it will be applied in the `UserModel`'s `applyEvent()` method:

```javascript
applyEvent (event) {
  const data = event.data
  switch (event.name) {
    …,
    case UserPropertyChangedEvent:
      this[data.property] = data.value // this.lastname = 'Doe'
      this.updated(event.createdAt)
      break
    …,
  }
}
```

> :warning: Note that `UserModel` extends `AggregateRoot`. The use of this class has been deprecated in favor of [`ImmutableAggregateRoot`](https://github.com/RHeactorJS/event-store/blob/master/src/immutable-aggregate-root.js).


After the command has been handled, a response is containg the new version of the entity.

> :warning: Read about why this should be changed in the future [here](https://github.com/RHeactorJS/server/blob/master/TODO.md#process-backend-events-asynchronously).

## 4. Display the updated user

Now, the UI can either optimistically update the view data and increase the version counter for that model by 1, or refetch the model data from the server.

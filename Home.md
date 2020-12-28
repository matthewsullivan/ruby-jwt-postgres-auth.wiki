<img alt="Stack Logos" src="https://www.static.matthewsullivan.media/rjp.png" width="480" />

## Ruby, JWT, and Postgres Authentication
Lightweight Ruby on Rails user registration/login GraphQL API that returns stateless [json web tokens](https://jwt.io/) to access secured mutations and queries.

#### Database
Install Postgres

https://postgresapp.com/

Create database

    $ createdb rjpa_test

#### Setup
Install dependencies and build database

    $ bundle install && rails db:migrate


#### Serve
    $ rails s

#### Setup
Install dependencies and build database

    $ bundle install && rails db:migrate

#### Graphiql
_Register_ Mutation
```
mutation($input: RegisterInput!) {
  register(input: $input) {
    email
    firstName
    lastName
  }
}
```

Query Parameters

```
{
  "input": {
    "firstName": "[FIRST_NAME]",
    "lastName": "[LAST_NAME]",
    "authProvider": {
      "credentials": {
      	"email": "[EMAIL]",
    	"password": "[PASSWORD]"
      }
    }
  }
}
```

***

_Login_ Mutation
```
mutation ($input: LoginInput!) {
  login (input: $input){
    token
    user {
      email
      firstName
      lastName
    }
  }
}
```

Query Parameters

```
{
  "input": {
    "credentials": {
      "email": "[EMAIL]",
      "password": "[PASSWORD]"
    }
  }
}
```

***


_UpdateUser_ Mutation
```
mutation ($input: UpdateUserInput!) {
  updateUser (input: $input){
    user {
      email
      firstName
      lastName
    }
  }
}
```

Query Parameters

```
{
  "input": {
    "arguments": {
      "email": "[EMAIL]",
      "firstName": "[FIRST_NAME]",
      "lastName": "[LAST_NAME]",
      "password": "[PASSWORD]",
      "token": "[JWT_TOKEN]",
    }
  }
}
```
***


_FetchUser_ Query
```
query ($input: FetchUserInput!) {
  fetchUser(input: $input) {
    user {
      firstName
      lastName
    }
  }
}
```

Query Parameters

```
{
  "input": {
    "arguments": {
      "id": "[USER_ID]",
      "token": "[JWT_TOKEN]"
    }
  }
}
```

#### Test
    $ rails test

    
## Contributing
Pull requests are welcome. For major changes, open an issue first to discuss what you would like to change.

Please make sure to update and or write tests as appropriate.

## License
[MIT](https://choosealicense.com/licenses/mit/)

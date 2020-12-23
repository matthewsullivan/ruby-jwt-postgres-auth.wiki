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

#### Graphiql
_Register_ Mutation
```
mutation($input: RegisterInput!) {
  register(input: $input) {
    firstName
    lastName
    id
    email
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
      firstName
      lastName
      email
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
      firstName
      lastName
      email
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
      id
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

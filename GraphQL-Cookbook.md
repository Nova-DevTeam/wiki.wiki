## Table of Contents
* [Adding new Type](#adding-a-new-type)
* [Adding type resolver](#adding-resolver)
* [Adding custom field resolver](#adding-custom-field-resolver)
* [Adding One-to-Many connections](#adding-one-to-many-connections)
* [Adding One-to-Many connections](#adding-many-to-one-connections)
* [Adding Mutations](#adding-mutations)

***
## Adding a new type
First thing you need to do when you add a new GraphQL API is to add a GraphQL type.
We define them in `yml` files stored in `src/Mention/GraphQLBundle/Resources/config/graphql/default`. You may want to add a sub-directory if you are going to add many related types.

### Here is a basic example for a blog post:
First you create `Post.types.yml` file with this content:

```yaml
Post:
    type: object
    config:
        description: "Blog post"
        fields:
            id:
                type: "GlobalID!" # the ! exclamation mark means that this field is non nullable
            content:
                type: "String!"
                description: "Posted text"
            likesCount:
                type: "int!"
                description: "Number of likes"

```
As you see here type must include at least `type` and `config` fields. Also it is important to add `description` to type and its fields.

Now if you run `./tools/graphql-dump-schema.sh` and then go to `http://web.d.mention.net/graphiql` you will find this new type in the Documentation Explorer on the right.

*/!\ At this moment you have a Type, but in order to use it you must also implement a **Resolver** that will transform internal data structures to GraphQL entity. See section below*

#### You may want to use interfaces for multiple similar types
For example instead of just Post we also want to add Event and Poll. We want to make sure that all three types will share `ID` and `likesCount` fields.

For this you need to define an interface:
```yaml
BlogContent:
    type: interface # <--- Here we that it is an interface
    config:
        description: "Content shown on timeline"
        fields:
            id:
                type: "GlobalID!"
            likesCount:
                type: "int!"
                description: "Number of likes"
```

And now we need to tell that `Post` type implements this Interface

```yaml
Post:
    type: object
    interfaces: [BlogContent] # <-- Here we tell that we implement BlogContent interface
    config:
        description: "Blog post"
        fields:
            id:
                type: "GlobalID!"
            content:
                type: "String!"
                description: "Posted text"
            likesCount:
                type: "int!"
                description: "Number of likes"

```
When you implement an interface you must include all fields from Interface. But you also may add your own fields like `content` here. Poll type would inlcude somethings like `pollOptions: [...]`

*/!\ In some cases GraphQL library does not detect the newly created types implementing some interfaces. If you are sure that all your code is correct but still see something like "Could not find possible implementing types for FooInterface in schema" then you may want to add your type name into `app/config/graphql.yml` `overblog_graphql -> definitions -> schema -> default -> types` *

But these types are not usable yet because you need a `Resolver`.
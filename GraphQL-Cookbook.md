## Table of Contents

* [Introduction](#introduction)
* [Adding new Type](#adding-a-new-type)
* [Adding type resolver](#adding-resolver)
* [Adding custom field resolver](#adding-custom-field-resolver)
* [Adding One-to-One connection](#adding-one-to-one-connection)
* [Adding One-to-Many connections](#adding-one-to-many-connections)
* [Adding Mutations](#adding-mutations)

***
## Introduction

***
## Adding a new type
When you build a new GraphQL API, the first thing you need to do is to add a GraphQL type.

We define it in `{type_name}.schema.ts` file stored in `src/schema`. You may want to add a sub-directory if you are going to add many related types.

### Let's see with a basic example for a blog post:
First, you create `post.schema.ts` file with this content:

```typescript
import { ObjectId } from 'mongodb'
import { prop as Property } from '@typegoose/typegoose'
import { Field, ObjectType, Int } from 'type-graphql'

@ObjectType({
  description:
    'Blog Post',
})
export class Post {
  @Field()
  readonly _id: ObjectId

  @Field(() => String, { nullable: false })
  @Property({ required: true })
  title: string

  @Field(() => String, { nullable: false })
  @Property({ required: true })
  content: string

  @Field(() => Int, { nullable: false })
  @Property({ required: true, default: 0 })
  likes: number
}
```

Now, you can initialize and retrieve you model from _MongoDB_ by adding this code to the model class:

```typescript
export const PostModel = getModelForDb(
  "myDatabaseName",
  getModelForClass(Post)
);
```
* `getModelForClass()` compiled a given class (`Post`) into a mongoose model
* `getModelForDb()` is used to be able to store model on different database (`@return` the model)

> At Nova, you can store models on **two** different DBs: `default` & `trading_bot`


At this moment you have a **Type**, but in order to use it you must also implement a **Resolver** that will transform internal data structures into GraphQL entity.

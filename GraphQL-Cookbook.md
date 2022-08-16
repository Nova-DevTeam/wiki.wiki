## Table of Contents

* [Introduction](#introduction)
* [Adding new Type](#adding-a-new-type)
* [Adding new type resolver](#adding-resolver)
* [Adding One-to-One connection](#adding-one-to-one-connection)
* [Adding One-to-Many connections](#adding-one-to-many-connections)
* [Adding custom field resolver](#adding-custom-field-resolver)
* [Documentation](#documentation)

***
## Introduction

***
## Adding a new type
When you build a new GraphQL API, the first thing you need to do is to add a GraphQL type.

We define it in `{type_name}.schema.ts` file stored in `src/schema`. You may want to add a sub-directory if you are going to add many related types.

#### Let's see with a basic example for a blog post:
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
  @Property({ required: true, default: 0 }) // set a default value when creating a new Post object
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

But before going to the next step, we need to define an input for our GraphQL type. Without it, GraphQL would not know what data to ask for as input, in order to create a new Post. There are different methods to do this. Here is one of them:

Still in our `post.schema.ts` file, add the following code:

```typescript
@InputType()
export class PostInput {
  @Field({ nullable: true })
  id?: ObjectId;

  @Field(() => String)
  title: string;

  @Field(() => String)
  content: string;

  @Field(() => Int, { nullable: true })
  likes: number;
}
```

Here we go 🚀  ! Good job. Let's go to the next step !

***
## Adding Resolver

Now you want a code that would fetch a `Post` from **MongoDB** and render it to user.
So, let's create `post.resolvers.ts` file stored in `src/resolvers`.

```typescript
@Resolver(() => Post)
export default class PostResolver {
  constructor(private postService: PostService) {
    this.postService = new PostService();
  }

  @Query(() => Post)
  post(
    @Arg("postId", () => ObjectIdScalar) postId: ObjectId
  ) {
    return this.postService.find(postId);
  }

  @Query(() => [Post])
  posts() {
    return this.postService.findAll();
  }

  @Mutation(() => Post)
  createPost(
    @Arg("input") input: PostInput
  ): Promise<Post> {
    return this.postService.create(input);
  }

  @Mutation(() => Post)
  updatePost(
    @Arg("input") input: PostInput,
    @Ctx() ctx: Context
  ): Promise<Post> {
    return this.postService.update(input, ctx);
  }

  @Mutation(() => Boolean)
  deletePost(
    @Arg("postId", () => ObjectIdScalar) postId: ObjectId,
    @Ctx() ctx: Context
  ): Promise<boolean | undefined> {
    return this.postService.delete(postId, ctx);
  }
}
```

As you can see in the code above, there is no implemented logic. You have only told **GraphQL** how to resolve your type (`Post`). 

The logic of resolvers is located in the services package (also called repository).

Let's start by creating a new class `post.service.ts` in `src/service`:

```typescript
class PostService {
  async create(input: PostInput) {
    // some extra logic...

    return new PostModel({
      ...input,
    } as Post
  }

  async update(input: PostInput) {
    // Load input fields
    const { id, title, content, likes } = input;

    // some extra logic...

    // Find and update the post with new fields
    const postModel = await PostModel.findOneAndUpdate(
      { _id: id },
      {
        title,
        content,
        likes,
      },
      { runValidators: true, new: true } // Tell MongoDB to return the updated Post
    );

    if (!postModel) throw new Error('Post not found.')
    return postModel
  }

  async delete(postId: ObjectId) {
    const deletedPost = await PostModel.findOneAndDelete({ _id: postId })
    if (!deletedPost) throw new Error('Post not found.')
    return true
  }

  async findAll() {
    return PostModel.find({})
  }

  async find(_id: ObjectId) {
    return PostModel.findById(_id)
  }
}

export default PostService
```

The rocket is ready for the shift 🚀 ! 

All you have to do is to make the launch pad operational. 

To do so, go to `src/resolvers/index.ts` and define your new resolver:

```typescript
...
import PostResolver from './post.resolvers'

export const resolvers = [
  ...,
  PostResolver,
] as const
```

You're done 🔥 ! You can go to [http://localhost:8000/graphql](http://localhost:8000/graphql) and try your queries in the playground.

***
## Documentation
If you want to learn more about how to build on top of `nova-api`. Take a look at this:
1. [Type-GraphQL](https://typegraphql.com/docs/introduction.html)
2. [Mongoose](https://mongoosejs.com/docs/guide.html)


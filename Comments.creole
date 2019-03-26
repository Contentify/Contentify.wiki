The comments system is a built-in feature that is realised as a class: `Contentify\Comments` (aliased as `Comments`) Every comment has two attributes that connect it to a content object: `foreignType` is the name of the object type, for example, the name of a model such as "news". `foreignId` is optional (`null` or `int`) and is the ID of the related object.

> `foreignType` is not limited to the use of models. It can be any string as long as it's a unique identifier. If you introduce a new type, ensure its unique, for example by using the full qualified name of the model it refers to.

Due to its flexibility, all comments are stored in a single database table. The comment system is independent. There is no direct connection between the comment class and a controller or model. This makes it easy to integrate.

Call the `show` method to render the comment widget in a template:

```php
{{ Comments::show('news' /** foreignType **/ , $news->id /** foreignID **/) }}
```

Simple, right?

### Count comments

Laravel doesn't support relations that have composite foreign keys. Therefore models cannot establish a relationship to the `Comment` model. A common task is to count the comments that are related to an entity (for example a news post). The `Comment` class offers the `count` method to perform this task:

```php
// Excerpt of the news model
public function countComments()
{
    return Comment::count('news', $this->id);
}
```


## Introduction

The idea of the selected **Infrastructure** is to treat the `classes` as `objects`, and be able to receive messages as if they `regular instances`. The key for *polymorphism* if to share a common template for all involved objects.


```C
typedef struct Object_c* Object_t;
typedef struct Class_c* Class_t;

// Object Container
struct Object_c {
  Class_t class;
};

// Class Container
struct Class_c {
  Class_t class;
  Class_t superclass;
  char *name;
  size_t instanceSize;
  Method_t *methods;
};
```

Any other object like the `Class_c` container, will have the following form:

```C
struct Type_c {
  Class_t class;
  // ... more information
}
```

![Classes](http://i65.tinypic.com/300e05c.png)

## Explanation
### Instances
An instance of `String` or `Object` has a straight forward explanation. They have a reference to it's `class`, that what makes them instance of their class. This `class` has all the information to handle the behavior of it's instances:
* The methods an instance responds.
* The size of the containing `struct`.
* The name of their class.
* Etc..

In the case of `String` class and instance:

```C
typedef struct String_c *String_t;

// Instance Container
struct String_c {
  Class_t class; // Points to the 'String' class.
  char *str;
};

// Class Container
struct StringClass_c {
  Class_t class;         // Don't look at this yet.
  Class_t superclass;    // Will point to `Object`
  char *name;            // Will say something like `String`
  size_t instanceSize;   // Will say something like sizeof(struct String_c)
  Method_t *methods;     // Will have the array of accepted methods.
};

static StringClass_c _stringClass;
const Class_t String = &_stringClass;
``` 

### Classes
We try to treat `classes` as `objects` also, so they need to be instances of some class. Here is were the `MetaClass` takes place. We can explain this with some ideas:

* `MetaClass` is the class of the `Object` class. 
* `String` class it's also a `class`, it needs a class to handle itself. 
* `StringClass` it's a specialization of `MetaClass`, so it inherits from it.
* `MetaClass` it's also an `Object`, so inherits from it.
* `MetaClasses` are objects itself, they are they own instance, this is how they respond to methods.

We can handle `MetaClasses` in the same way we treat classes.

```C
typedef struct Object_c* Object_t;
typedef struct Class_c* Class_t;
typedef struct String_c* String_t;

struct Class_c {
  Class_t class;
  Class_t superclass;
  char *name;
  size_t instanceSize;
  Method_t *methods;
};

struct StringClass_c {
  Class_t class;
  Class_t superclass;
  char *name;
  size_t instanceSize;
  Method_t *methods;
};


static struct Class_c _object;
static struct Class_c _objectMeta;
static struct StringClass_c _stringClass;
static struct StringClass_c _stringMetaClass;

const Class_t Object = &_object;
const Class_t MetaClass = &_objectMeta;
const Class_t StringMeta = &_stringMetaClass;
const Class_t String = &_stringClass;

void initializationMechanism() {
   _object.class = MetaClass;
   _object.superclass = NULL;          // Object doesn't have a superclass
   _objectClass.class = MetaClass;
   _objectClass.superclass = Object;
   _stringClass.class = StringMeta;
   _stringClass.superclass = Object;
   _stringMetaClass.class = StringMeta;
   _stringMetaClass.superclass = MetaClass;  
}
```
 





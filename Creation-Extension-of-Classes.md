When creating a new class, you are inheriting at least from `Object`. We will do this using `Integer` as an example.

You need to create a few files and modify others:
* `include/Integer.h` : The public API for the new class.
* `include/extend/Integer.h` : The private API for new class.
* `src/Integer.c`: The implementation
* `include/Methods.h` : The defined methods.
* `include/ClassLoaders.h` : The file that holds the class loaders.

### include/Integer.h

This file will have the public API for the new class. This file exports the `Integer` symbols pointing to the new created class. Also exports `Integer_t` as a symbol. this is not strictly necessary since we could use `Object_t` as type, but it's nice. In addition, what it's exported is the class loader to be added to 

```C
/* include/Integer.h */
#ifndef _INTEGER_H_
#define _INTEGER_H_

void integerClassLoad();

typedef struct Integer_c* Integer_t;

extern const Class_t Integer;

#endif
```

### include/extend/Integer.h
This file exports all the information needed to extend to any class using `Integer`. It has the `IntegerMeta`, the object that holds the `Integer` class and the needed loaders to load subclasses.
```C
#ifndef _EXTEND_INTGER_H_
#define _EXTEND_INTGER_H_

#include <extend/Object.h>
#include <Integer.h>

extern const Class_t IntegerMeta;

void loadIntegerClass(Class_t class);

void loadInteger(Class_t class);

#endif
```
### src/Integer.c
This has the actual implementation of the Class. You need to:

* Declare the `struct` holding the instance `Integer_c``(1)` and it class `IntegerClass_c``(2)`.
* Also configure the starting template for `IntegerClass_c``(3)` information `structs`. 
* Actually point the declaration of the used classes `(4)`
* Declare some methods. `(5)`
* Configure the class loaders. Also you need to call the `super` class. `(6)`
** Using the methods declared in `include/Methods.h` as index
* Write the function to call the class loaders.

```C
#include <extend/Integer.h>
// (1)
struct Integer_c { 
  struct Class_c* class;
  int value;
};
// (2)
struct IntegerClass_c {
  Class_t class;
  Class_t superclass;
  char *name;
  size_t instanceSize;
  Method_t *methods;
};

// (3)
static struct IntegerClass_c integer = {NULL, NULL, "Integer", sizeof(struct IntegerClass_c)};
static struct IntegerClass_c integerMeta = {NULL, NULL, "IntegerMeta", sizeof(struct IntegerClass_c)};
// (4)
const Class_t Integer = &integer;
const Class_t IntegerMeta = &integerMeta;

// (5)
static void _init(Integer_t this, va_list* list) {
  int value = va_arg(*list, int);
  this->value = value;
}

static char* _toString(Integer_t this, va_list* list) {
  //TODO: Collect memory
  char *ret = malloc(11);
  sprintf(ret, "%d", this->value);
  return ret;
}

static int _equals(Integer_t this, va_list* list) {
  Integer_t other = va_arg(*list, Integer_t);
  if(other == NULL) {
    return false;
  }
  if(this->class != other->class) {
    return false;
  }
  return this->value == other->value;
}

// (6)
void loadInteger(Class_t class) {
  loadObject(class);  // Load the `object` part of the class

  struct IntegerClass_c *clazz = class;

  clazz->class = IntegerMeta;

  clazz->superclass = Object;

  clazz->methods[init] = (Method_t) &_init;
  clazz->methods[toString] = (Method_t) &_toString;
  clazz->methods[equals] = (Method_t) &_equals;
 
}

void loadIntegerClass(Class_t class) {
  loadObjectClass(class); // Load the `object` part of the meta class.
  
  struct IntegerClass_c *clazz = class;

  clazz->class = IntegerMeta;
  clazz->superclass = MetaClass;
}
// (7)
void integerClassLoad() {
  loadInteger(Integer);
  loadIntegerClass(IntegerMeta);
}
```
### include/Methods.h
You may write all new method defined in the implementation

```C
#ifndef _JFFCONFIG_H_
#define _JFFCONFIG_H_

// All method names goes here
typedef enum {
  new = 0,   // This should be set to 0.
  init,
  getClass,
  toString,
  equals,
  lenght,
  _dummyMethod // This should be always defined last
} Invoke_t;

#endif
```

### include/ClassLoaders.h

Add the class loader to the Class Loaders array.

```C
#ifndef _CLASSLOADERS_H_
#define _CLASSLOADERS_H_

//Class To be loaded
typedef void (*ClassLoader_t)(void);
extern ClassLoader_t classLoaders[];

void objectClassLoad();
void stringClassLoad();
void integerClassLoad();

ClassLoader_t classLoaders[] = {
  objectClassLoad,
  stringClassLoad,
  integerClassLoad
};
#endif
```



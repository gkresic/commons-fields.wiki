# Motivation

Working with complex object graphs in today's apps poses many challenges.

Consider this simple data model:

```
/** Place where boats sleep */
Marina:
+ id : String
+ name : String
+ latitude : Double
+ longitude : Double
+ manager : Person
+ berths : List<Berth>
+ depths : Integer[][]
```

```
/** Docking berth at marina */
Berth:
+ id : String
+ boat : Boat
```

```
/** Any person in the app, may it be marina staff, boat crew, skippers, etc. */
Person:
+ id : String
+ name : String
+ email : String
+ permissions : Set<String>
+ boat : Boat
```

```
/** Any vessel in app */
Boat:
+ id : String
+ name : String
+ type : String
+ homeport : Marina
+ skipper : Person
+ crew : List<Person>
```

Probably everyone's first impulse is to represent this graph in a way so that every object used contains
fully initialized subobjects (all of them): every `Marina` instance will contain fully initialized `manager`
and fully initialized `berths` (note that `berths` represents an *array* so here we are talking about fully initialized
_every member_ of that array). Every `manager` will, in turn, contain fully initialized `boat` just like every berth
will have fully initialized `boat`. Boats will contain their sub objects etc.

So called "full graph".

Working with full graphs is simple since everything your root object references is already initialized.
However, sooner or later (and from my experience it usually ends up to be "sooner"), some inevitable
problems pop out.

### Problems

#### Cyclic references

Object A as a member contains instance of object B which, in turn, contains instance of object A (graph
theorists call this a "[cycle](https://en.wikipedia.org/wiki/Cycle_(graph_theory))"). Cycles may not be as simple as
former example, but may arise in 3rd, 4th or even deeper references, making them increasingly difficult to spot and avoid.

Examples from our sample model:

* **Person** → `.boat` → **Boat** → `.skipper` → **Person**
* **Marina** → `.manager` → **Person** → `.boat` → **Boat** → `.homeport` → **Marina**
* **Marina** → `.berths` → **Berth** → `.boat` → **Boat** → `.homeport` → **Marina**

#### Access control

Often our model contains objects with attributes that may need certain access rights to read.
For example (and this is a fairly common pattern) take `Person` objects that describe users in our app.
Not every client working with `Boat` should be able to read which permissions every crew member on that boat
has (`boat.crew[].permissions`) nor is it GDPR-compliant to expose their email addresses (`boat.crew[].email`).

#### Versioning

If project contains multiple components (most obvious example are mobile apps that communicates with backend or (much worse)
any 3rd party's client for your public API) usually it's not simple - if even possible - to synchronize upgrades
to every component in the ecosystem (for example, the long review process on app stores is something none of us can control).
If we, for example, grow our app to foreign markets, we may need to extend definition of `Person` with additional
attribute `language`. But when we now receive request from some client to persist a person and client doesn't set
`language` attribute, how will we know if client requested setting that attribute to empty value or it didn't initialize
it simply because it didn't know about its existence (client was still not upgraded to support that attribute) and we
should instead default it to previously implied value?

Same goes when we deprecate some existing attribute and wish to raise a warning whenever some client makes a request
expecting that attribute to be present.

#### Bloat

Sometimes objects contain either big, calculated-on-demand or somehow else 'expensive' attributes which may be needed
only occasionally (in our demo case it would be the `depth` matrix in `Marina`). If we read/calculate and send to clients
such attributes on *every* request, communication will be unnecessarily slow not to mention load on our backend.

Of course, every mentioned problem (cycles, access control, versioning) could be solved with a more or less ugly hack.
But hacks are not what we should be striving for.

### Possible solutions

None of the mentioned problems are new and certainly I'm not the only one who tried to solve them. And I tried many things:

1. Work with a full graph. Obviously, this phase didn't last for long :).

1. Hold only IDs for every sub object and fetch their attributes on demand. And that's how I met set of problems commonly
   referred to as "waterfall effects".

1. Specialized DTO (data transfer objects) for every specific request type which led me to copy/paste hell.

1. [RequestFactory](http://www.gwtproject.org/doc/latest/DevGuideRequestFactory.html) was an interesting new concept
   in the mid 00s popularized by [GWT](http://www.gwtproject.org/). Although its abandoned now, it heavily influenced
   commons-fields.

1. Finally, [GraphQL](https://graphql.org/) is most recent take on this problem, by far best implemented, documented and
   supported. However, it's not a silver bullet:

    * Returned objects are for one-time usage and are not meant to be passed between functions since it's not possible
      to track what has been initialized in them. In other words, only function that originally fetches an object knows
      if some empty attribute really holds no value or it's empty because it wasn't fetched from the backend.

    * Field declarations used for selecting specific attributes in objects are strings which, according to my experience,
      leads to long-term problems when upgrading object graph in same way dynamically typed languages causes problems with
      misspelled variable names.

    * Protocol is, [according to its own authors](https://graphql.org/learn/best-practices/#server-side-batching-caching),
      pretty "chatty" and requires various addons like [DataLoader](https://github.com/graphql/dataloader) to keep roundtrips
      to backing stores on sane levels.

    * Although it declares itself as "protocol agnostic", there are very few references on using it outside of HTTP scope.
      It probably can be done, but then you are on your own.

    * Finally, and most importantly for me, GraphQL (+extras) represent significant dependency, not that much in sheer
      size (it seems these days nobody cares for few MBs more or less) as much in terms of "cognitive load" on how much
      it takes to learn, master and debug projects based on such complicated 3rd party libraries. Not to mention that it can
      end up abandoned at any point in time, leaving you without support to cope alone with it in the future ("That's not
      possible!", you say? Read my lips: CORBA, SOAP, RequestFactory, ...).

### Meet commons-fields

So, generic solutions are not easily achievable.

But, what if we don't need a "generic" solution? What if amount of own code required to accomplish nearly the same functionality
is equivalent to or possibly even smaller than what's required for integrating external libraries/framework? What if John Carmack
was right, after all:

> _"Sometimes, the elegant implementation is just a function. Not a method. Not a class. Not a framework. Just a function."_

Personally, I can't shake the feeling that the solution can be rather simple if we do not try to make it generic. If we commit
ourselves to certain simple design patterns and introduce few simple lines of code in every class which attributes we
would like to selectively retrieve, we may easily end up with solution that both has *less boilerplate* and *better performance*
than any existing generic library.

[Prove me wrong](https://github.com/gkresic/commons-fields/issues).

Many times we need to persist only few object attributes which usually leads us to specialized methods, each extracting
from object only  attributes it should persist and then passing that attributes to specialized store logic (most commonly
some specialized `UPDATE` SQL statement).

Using partially initialized objects we are able to implement only one modify method which updates any requested set of attributes.
It is up to your preference would you send fields describing attributes to persist as separate parameter or you prefer
to iterate over all object's initialized fields and update all attributes they reference.

Since updating one attribute may also alter some other (calculated, etc.) attributes, consider sending to modify also one
additional parameter describing object graph this versatile modify should (re)initialize.

Look at [`CRUDFieldsService`](/gkresic/commons-fields/blob/master/src/main/java/com/steatoda/commons/fields/service/crud/CRUDFieldsService.java) for one
possible approach to this concept.


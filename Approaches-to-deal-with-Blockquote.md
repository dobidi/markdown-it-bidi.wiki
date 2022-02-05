There are three Approaches

1. **Gitlab Approach:** Only give `dir="auto"` to the blockquote element and not any child elements in it.
    This approach has one bug: all the content follows the direction of the first element in the blockquote 
2. **Github Approach:** Don't give `dir="auto"` to the blockquote but to its child the way we do out of blockquote
    This approach has one bug: The blockquote element itself doens't get any direction based on its content. there is one workaround which is to give the style to child elements of blockquote which result in horrible outcomes with lists and tables.
3. **iMrDJAi Approach:** Add `dir="auto"` to all block elements except first child of another block element
    This approach has one issue: it breaks its general rule of applying `dir="auto"` to all block elements.

In terms of result, only the 3rd approach produce desirable result.
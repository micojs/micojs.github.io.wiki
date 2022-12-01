MicoJS is a growing subset of JavaScript.

This is a list of standard JS features that haven't been implemented yet:
- for (... in someObject) - would be pretty inefficient. We do have for (... of someArray), though.
- try{ ... } catch(error){} - shouldn't be needed 
- async and await, shouldn't be needed.
- coroutines - shouldn't be needed.
- import use "include /path/to/file.js"; instead.
- a = b ? c : d: I totally forgot to do the ternary operator, will add support for it eventually
- a = b?.c will add support for the ?. operator eventually as well. 
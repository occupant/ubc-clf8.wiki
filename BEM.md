## Resources
[BEM Official Docs](http://getbem.com/introduction/)

[BEM Rundown on Smashing Magazine](https://www.smashingmagazine.com/2014/07/bem-methodology-for-small-projects/)

## Concerns
How do we maintain clear BEM objects, elements and states?

[BEM - Making your first move](https://www.smashingmagazine.com/2014/07/bem-methodology-for-small-projects/#making-your-first-move)

In comments, could denote BEM structure to clarify usage:

```
BLOCK select
    MOD disabled
    MOD multiple
    ELEMENT optgroup
    ELEMENT option
        MOD disabled
        MOD selected

.select--disabled
.select__optgroup--disabled
```
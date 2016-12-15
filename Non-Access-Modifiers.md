Non Access Modifiers

final
static

Immutable


**Do you think all property of Immutable Object needs to be final?**

Not compulsory as we can easily achieve the same by making member as non-final but private and not changing them except in the constructor. Also, avoid providing setter methods for them. If it is a mutable object, then prevent leaking any reference for that member

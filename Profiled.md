*Trait* allowing objects to be profiled and/or to contribute to profiles of other objects.

###`.initProfiled(profileId, [profiles])`

ver: 0.2.0, chainable

Initializes profile for the current instance. Creates a `.profile` property on the object.

- `profileId` (string): String that identifies the current object in a profile collection. Each profiled instance is issued a profile collection under its `.profile` property, not single profile. This way, any contribution to the profile will be reflected in all profiles and consequently those objects by which they were created.
- `profiles` (`sntls.ProfileCollection`): Optional profile collection. When specified, the current profiled object will add its own profile to this collection. When omitted, a new profile collection will be created with one profile in it.

###`.getProfile()`

ver: 0.2.0, returns: `sntls.ProfileCollection`

Retrieves the `.profile` property of the profiled object.
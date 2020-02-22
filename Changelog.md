This changelog is mostly useful for plugin developers, but still can be used by developers interacting directly with the library sourse code. For more detailed information about changes, see commit history.

This page is currently being brought up to date


# 23 Jul 2019
[Major update](https://github.com/p-o-n-y/pony/commit/7fe8de3995ac83ea5c2d560b8177ef90ae839a5d) 

Contents of pony have been almost completely overhauled (though same ideas apply), so rearrange access to the bus. Also the core functions are now structure members, so calls to them are also different. Built-in configuration entries parsing functions (more specifically, the ones used in plugins) have been removed, so now you can define your own (However, an analoge for them has been reintroduced on [15 Jan 2020](https://github.com/p-o-n-y/pony/commit/d63d77843c15498c40b1659c65e0dfa1243fc149)). 
Certain linear algebra functions are now available, #define PONY_LINAL to use them in this version.

# 16 Jul 2019
[First usable version of pony](https://github.com/p-o-n-y/pony/commit/6d5d9026f76096829895df8d2ba00c0d0a386332)
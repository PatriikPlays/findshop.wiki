There are a few reasons why your search results turn up nothing, such as:

# The search term may be too specific or misspelled
FindShop matches results based on exact matches to an item name (display name and item id). So, for example, if you were searching for slime blocks (`minecraft:slime_block`):
- `slime` would be matched to both the display name ("**Slime** Block") and the item ID (minecraft:**slime**_block)
- `slime_block` would be matched to the item ID (minecraft:**slime_block**)
- `slimeblock` would return **NOTHING** because the display name has a space in between "slime" and "block" and the item ID replaces this space with an underscore.

# FindShop doesn't have the shop
FindShop fetches shop information, including location, pricing & stock, from shops implementing the [ShopSync](https://github.com/slimit75/ShopSync) standard. Shops might not appear if:

* their software doesn't support ShopSync (see below for a list of shop software known to support ShopSync)
* their shop hasn't been configured to use ShopSync
* their shop hasn't been loaded recently

## Shop Software implementing ShopSync
*Last updated 2023-10-21*
Software                                         | Version  | ShopSync Standard (in latest ver) | Note
-------------------------------------------------|----------|-----------------------------------|-----
[Kristify](https://github.com/Kristify/Kristify) | >=1.3.0  | 1.1                               | Earlier versions may use an older ShopSync standard
[Kristed2](https://github.com/afonya2/kristed2)  | >=0.1.2  | <1.0                              | Not maintained; developer perm banned from SC
Kriston                                          | >=1.0.0  | <1.0                              | 
[Radon](https://github.com/Allymonies/Radon)     | >=1.3.30 | 1.1                               | Most common shop software
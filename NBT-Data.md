Example Protection 4 Book:
```js
{
  type: 'compound',
  name: '',
  value: { 
    StoredEnchantments: {
      type: 'list',
      value: {
        type: 'compound',
        value: [
          {
            lvl: { type: 'short', value: 4 },
            id: { type: 'short', value: 0 }
          }
        ]
      } 
    } 
  }
}
```


Display Meta for Items:
```js
{
  type: "compound",
  name: "",
  value: {
    display: {
      type: "compound",
      value: {
        Name: {
          type: "string",
          value: "Item Name"
        },
        Lore: {
          type: "list",
          value: {
            type: 'string',
            value: [
              "Line 1",
              "Line 2"
            ]
          }
        }
      }
    }
  }
}
```


Show https://minecraft.gamepedia.com/Player.dat_format#Item_structure for all tags.

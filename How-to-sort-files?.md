The chapter names of many books do not contain numbers or serial numbers, so when importing .epub as book, the order of the files is likely to be messy.

# Perfect solution

If you want the directory structure in Obsidian vault to be exactly the same as that in .epub book, or you just don’t like to see redundant prefixes, you can try the [obsidian-custom-sort](https://github.com/SebastianMC/obsidian-custom-sort) plugin . **It can do these things**.

Download the `custom-sort` plugin, then create a new note named `sort-spec` in the root directory of the folder you want to sort, and enter the content:

```
---
sorting-spec: "order-asc: advanced created"
---
```

Then right-click the folder and select `Then right-click the folder and select`. And **Everything is in order, exactly the same as in the .epub book**.
The chapter names of many books do not contain numbers or serial numbers, so when importing .epub as book, the order of the files is likely to be messy.

To solve this problem, you can try switching on `Serial number` setting and add a sequential prefix before the name of each folder and file. To make this look neater, you can also adjust the value of `SerialNumberDelta` so that the serial number of the first chapter is 1. **If the sequence number is negative, it will not be added to the prefix**.

Of course, no matter how beautiful the prefix is, obsidian will insist on putting all folders in front of files in the same directory. This will most likely result in the final directory structure in the Obsidian vault being different from that in the .epub book.

# Perfect solution

If you want the directory structure in Obsidian vault to be exactly the same as that in .epub book, or you just don’t like to see redundant prefixes, you can try the [obsidian-custom-sort](https://github.com/SebastianMC/obsidian-custom-sort) plugin . **It can do these things**.

Download the `custom-sort` plugin, then create a new note named `sort-spec` in the root directory of the folder you want to sort, and enter the content:

```
---
sorting-spec: "order-asc: advanced created"
---
```

Then right-click the folder and select `Then right-click the folder and select`. And **Everything is in order, exactly the same as in the .epub book**.
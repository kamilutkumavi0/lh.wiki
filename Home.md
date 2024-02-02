Welcome to the lh wiki!
ln is a mini ls clone that customizable for every system not all problem solved now but printing out like ls available. There is 5 flag available: --help (-h), --version(-V), --all(-a), --p-type(-p), --hiden(-g), --one-col(-o).

```bash
lh --all 
echo "Print not hiden files"

lh --all 
echo "Print hiden and not hiden files at the same time"

lh --hiden
echo "Print hiden files"


lh --p-type dir
echo "Print only directories"

lh --p-type file
echo "Print only files"
```
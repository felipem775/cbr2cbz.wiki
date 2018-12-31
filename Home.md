Renombrar todos los ficheros CBR del directorio:

```zsh
for i in *.cbr; do 
    ~/workspace/cbr2cbz/cbr2cbz "$i" "${i%.cbr}.cbz"
done
```
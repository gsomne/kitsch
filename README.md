# kisscm
workbook number 1

## 1
> Вывести отсортированный в алфавитном порядке список имен пользователей в файле passwd (вам понадобится grep)

``` zsh
grep -Eo '^[^:]+' passwd | sort

```

## 2
>Вывести данные /etc/protocols в отформатированном и отсортированном порядке для 5 наибольших портов

``` zsh
cut -f 2,3 protocols | sort -n -r | head -n 5
```


## 3
>Написать программу banner средствами bash для вывода текстов, как в следующем примере (размер баннера должен меняться!):
1. create a bash file
   ``` bash
   nano banner
   ```
2. script in ./banner
   ``` bash
   if [ $# - eq 0 }; then
        echo "use"
        exit 1
   fi

   text="$*"
   len=${#text}

   printf '+'
   printf -- '-%.0s' $(seq 1 $((len +2)))
   printf '+\n'

   printf '| '
   printf $text
   printf ' |\n'

   printf '+'
   printf -- '-%.0s' $(seq 1 $((len +2)))
   printf '+\n'
   ```
3. to make this file executable and run it use
   ``` bash
   chmod +x ./banner
   ./banner "hey there!"
   ```

## 4 
>Написать программу для вывода всех идентификаторов (по правилам C/C++ или Java) в файле (без повторений).
```
file="$1"

grep -oE '\b[a-zA-Z_][a-zA-Z0-9_]*\b' "$file" \
  | sort -u
```

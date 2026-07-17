# Source: https://github.com/Superyoshi94/GoAniFire/blob/master/grab_char.sh

[Superyoshi94](https://github.com/Superyoshi94) / **[GoAniFire](https://github.com/Superyoshi94/GoAniFire)** Public

- [Notifications](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire) You must be signed in to change notification settings
- [Fork 11](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)
- [Star 1](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)

 ## FilesExpand file tree

 master

/

# grab\_char.sh

Copy path

Blame

More file actions

Blame

More file actions

## Latest commit

## History

[History](https://github.com/Superyoshi94/GoAniFire/commits/master/grab_char.sh)

History

11 lines (10 loc) · 355 Bytes

## FilesExpand file tree

 master

/

# grab\_char.sh

Copy path

Top

## File metadata and controls

- Code

- Blame

11 lines (10 loc) · 355 Bytes

[Raw](https://github.com/Superyoshi94/GoAniFire/raw/refs/heads/master/grab_char.sh)

Copy raw file

Download raw file

Open symbols panel

Edit and raw actions

#!/bin/bash start=$1;end=$2; offset=${3:-$start}; for (( i = 0; i <= end - start; i++ )) do num=$(echo 000000$((i + offset)) | tail -c 8) curl "http://goanimate-wrapper.eu-4.evennode.com/characters/c-$((i + start))" -o "\_SAVED/char-$num.xml" -s; if \[ ! -s "\_SAVED/char-$num.xml" \]; then rm "\_SAVED/char-$num.xml"; break; fi echo $((i + offset)); done

1

2

3

4

5

6

7

8

9

10

11

#!/bin/bash

start=$1;end=$2;

offset=${3:-$start};

for (( i \= 0; i <= end \- start; i++ ))

do

num=$(echo 000000$((i + offset)) | tail -c 8)

curl "http://goanimate-wrapper.eu-4.evennode.com/characters/c-$((i + start))" -o "\_SAVED/char-$num.xml" -s;

if \[ ! \-s "\_SAVED/char-$num.xml" \]; then rm "\_SAVED/char-$num.xml"; break; fi

echo $((i + offset));

done
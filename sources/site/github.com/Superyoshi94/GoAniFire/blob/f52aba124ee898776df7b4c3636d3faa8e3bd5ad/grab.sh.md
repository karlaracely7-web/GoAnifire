# Source: https://github.com/Superyoshi94/GoAniFire/blob/f52aba124ee898776df7b4c3636d3faa8e3bd5ad/grab.sh

[Superyoshi94](https://github.com/Superyoshi94) / **[GoAniFire](https://github.com/Superyoshi94/GoAniFire)** Public

- [Notifications](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire) You must be signed in to change notification settings
- [Fork 11](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)
- [Star 1](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)

 ## FilesExpand file tree

 f52aba1

/

# grab.sh

Copy path

Blame

More file actions

Blame

More file actions

## Latest commit

## History

[History](https://github.com/Superyoshi94/GoAniFire/commits/f52aba124ee898776df7b4c3636d3faa8e3bd5ad/grab.sh)

History

12 lines (11 loc) · 487 Bytes

## FilesExpand file tree

 f52aba1

/

# grab.sh

Copy path

Top

## File metadata and controls

- Code

- Blame

12 lines (11 loc) · 487 Bytes

[Raw](https://github.com/Superyoshi94/GoAniFire/raw/f52aba124ee898776df7b4c3636d3faa8e3bd5ad/grab.sh)

Copy raw file

Download raw file

Open symbols panel

Edit and raw actions

#!/bin/bash start=$1;end=$2; offset=${3:-$start}; for (( i = 0; i <= end - start; i++ )) do num=$(echo 000000$((i + offset)) | tail -c 8) curl "http://goanimate-wrapper.eu-4.evennode.com/movies/m-$((i + start))" -o "\_SAVED/movie-$num.xml" -s; curl "http://goanimate-wrapper.eu-4.evennode.com/movie\_thumbs/m-$((i + start))" -o "\_SAVED/thumb-$num.png" -s; if \[ ! -s "\_SAVED/thumb-$num.png" \]; then rm "\_SAVED/movie-$num.xml"; rm "\_SAVED/thumb-$num.png"; fi echo $((i + offset)); done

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

12

#!/bin/bash

start=$1;end=$2;

offset=${3:-$start};

for (( i \= 0; i <= end \- start; i++ ))

do

num=$(echo 000000$((i + offset)) | tail -c 8)

curl "http://goanimate-wrapper.eu-4.evennode.com/movies/m-$((i + start))" -o "\_SAVED/movie-$num.xml" -s;

curl "http://goanimate-wrapper.eu-4.evennode.com/movie\_thumbs/m-$((i + start))" -o "\_SAVED/thumb-$num.png" -s;

if \[ ! \-s "\_SAVED/thumb-$num.png" \]; then rm "\_SAVED/movie-$num.xml"; rm "\_SAVED/thumb-$num.png"; fi

echo $((i + offset));

done
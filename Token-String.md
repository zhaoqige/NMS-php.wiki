### in Linux:
`echo -n "string" > seed.txt`

`md5sum seed.txt | awk '{print $1}'`

or

`md5sum seed.txt | cut -d ' ' -f 1 | tr -d "\n"`

result: b45cffe084dd3d20d928bee85e7b0f21

### in php:
`echo md5("string"); // b45cffe084dd3d20d928bee85e7b0f21`
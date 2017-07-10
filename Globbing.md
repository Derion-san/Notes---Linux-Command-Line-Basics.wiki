For advanced filtering (often used with ls command) - **Be careful!** Everything is case sensitive: jpg != JPG

`*`
Can stand for any number of characters: `ls *.html` or `ls app*`

`?`
Stands for a single character ls `app.h?ml`

`{list,of,things,that,can,be,here}`
The expressions in the brackets have to match the with the searched terms for example: `ls testSite.{html,css}`

`[a,b,c]`
Similar to curly brackets above but for single character `ls test[S,s]ite.html`

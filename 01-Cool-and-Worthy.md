This problem had you implement methods where they give you a word and ask you to return whether or not the word follows a certain property.

### No Consecutive Vowel
This was the first method they had you implement. To check this, my code goes item by item, and if there is a vowel (first `if`-statement) followed by another vowel (second `if`-statement), then it immediately returns `false`. If it reaches the end of the string and no pairs of consecutive vowels have been found, then it returns `true`.

### No Commonly Used Bigrams
This was the second method they had you implement. To check if it contains any common bigrams, I iterated over an array containing every common bigram, and then checked them one by one. `String.contains(String)` returns true if and only if the string upon which the method is called is contained somewhere within. `str1.contains(str2)` is equivalent to `str1.indexOf(str2) == -1`.
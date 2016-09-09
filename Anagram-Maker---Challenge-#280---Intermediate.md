# Anagram Maker - Challenge #280

[Challege Desciption](https://redd.it/4zcly2)

## What's it do?

As the name might suggest, the Anagram maker takes a string and produces and anagram. What's interesting about this program is that it produces (usually) multiple randomly generated anagrams. This is not an exhaustive script. Once it finds a single solution, it moves on.

## Interesting Code

The method that produces the anagram, `anagram_multi_word`, searches a shuffled dictionary for a word that could be part of the chain of anagram words. After iterating through the whole dictionary, and finding nothing, if there is not a valid solution, it calls itself, reshuffles the dictionary, and tries again.

## Frustrations

I had some trouble with the recursion, but it works like a dream now.

## Other notes

### This program took a little longer than I wanted, and has some obvious flaws.
* It only produces one anagram
* Even though it's not technically _brute force_, I made the program abort after x number of tries.
* No CLI, I was a little rushed.

## If I had to do it again

I read a few web pages on anagram algorithms, and for anagrams that follow a word:word ratio, I think a hash table of dictionary (letters in the words sorted alphabetically) searched against your own word (letters sorted alphabetically) will give you a list of all the possible anagrams of that word, and very quickly too.

## Conclusion

An excellent challenge, very enjoyable, minimal headbanging.
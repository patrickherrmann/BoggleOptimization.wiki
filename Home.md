## Boggle

### Play
If you're not familiar with the game of boggle, it consists of a grid of letters. For example:

<pre><code>a b c d
e f g h
i j k l
m n o p
</code></pre>


The goal of players is to find as many words as they can within the grid. To find a word, start at a board position, and travel to any adjacent letter (including diagonally), adding that letter to your word fragment. Once a board position has been used, it cannot be used again in the same word. So in the board above "fin" is a valid word, but "pop" is not. 

### Scoring
Words of less than 3 letters do not count.
3 and 4 letter words are 1 point each,
5 letter words are 2 points each,
6 letter words are 3 points each,
7 letter words are 5 points each, and
8+ letter words are 11 points each.

## Solving Boggle boards

For this project, I've defined "solving" a Boggle board as finding the total number of words in the board and the total number of points summed by all the words. To accomplish board solving as quickly as possible, I've implemented several very specific data structures.

### The Word List Trie
The list of words is stored in a trie. There is a root node that has as children nodes for each first letter of a word. Each node has children for each possible next letter based on a word list given. Rather than storing the dictionary as a plain list of words and building the trie by iterating over the words, I designed an alternate format for persisting lists of plain words. 
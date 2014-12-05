Why boggle? Solving boggle boards in an efficient way is a fun challenge. Searching for very high scoring boggle boards is even more challenging, and a perfect exercise for optimizing problems with large search spaces. The methods applied to solving and optimizing boggle boards are applicable to many real world problems.

## Boggle

### Play
If you're not familiar with the game of boggle, it consists of a grid of letters. For example:


    a b c d
    e f g h
    i j k l
    m n o p


The goal of players is to find as many words as they can within the grid. To find a word, start at a board position, and travel to any adjacent letter (including diagonally), adding that letter to your word fragment. Once a board position has been used, it cannot be used again in the same word. So in the board above "fin" and "knife" are valid words, but "pop" is not. 

### Scoring
Words of less than 3 letters do not count.
3 and 4 letter words are 1 point each,
5 letter words are 2 points each,
6 letter words are 3 points each,
7 letter words are 5 points each, and
8+ letter words are 11 points each.

## Solving Boggle Boards

For this project, I've defined "solving" a Boggle board as finding the total number of words in the board and the total number of points summed by all the words. To accomplish board solving as quickly as possible, I've implemented several very specific data structures.

### The Word List Trie

The list of words is stored in a trie. There is a root node that has as children nodes for each first letter of a word. Each node has children for each possible next letter based on a word list given. Rather than storing the dictionary as a plain list of words and building the trie by iterating over the words, I designed an alternate format for persisting lists of plain words.

Each node is printed sequentially in the following format. First, the letter it represents is printed. The letter is printed in lowercase, unless it ends a word, in which case it is printed uppercase to indicate such. Next the number of child nodes are printed. To restrict this number to one character (there are 27 possible values here, 0 - 26), it is printed as a subset of ascii, @ - Z. So @ indicates no children, A 1, B 2, and Z 26. So here's an encoding of the words "one", "two", "three", "four", "five":

`~oAnAE@tBwAO@hArAeAEfBoAuAR@iAvAE@`

The '~' at the beginning is the character for the root node, which is arbitrary. Adding the plurals of these words emphasizes the actual compression that occurs as more real words are added:

`oAnAEAS@tBwAOAS@hArAeAEAS@fBoAuARAS@iAvAEAS@`

Adding the words "ones", "twos", "threes", "fours", and "fives" barely grows the code because they are mostly the same. Encoding Scrabble's Tournament Word List (TWL) brings the size of the word list down from about 1.7MB to about 0.7MB. More importantly, the encoded words are much faster to load into the trie data structure. Each child count indicator tells the program exactly how much space to allocate, so the entire trie is read into place with no wasted memory in one quick pass of the encoded words. Loading the word list becomes a negligible startup cost. A utility for encoding/decoding word lists is included in the repository.

Also included in the trie during construction is the precalculated score of each word. After passing in a function to determine the points associated with a given word length, all the scoring is embedded into the trie before any boards are considered.

### The Visited Positions Tree

When traversing the board, it is essential to keep track of which points have already been visited. When we are exploring the board starting at some letter (as we do in our heads when solving manually), we form a tree branching out from that letter. Doubling back to the same branch of the tree is illegal. The data structure is designed to reflect this.

The structure is a doubly linked tree, where each node links to its parent, a sibling (if any) and a child (if any). With this structure, any reference to a leaf node can be treated as a linked list of visited board positions. Using the parent reference as the next node in the list, all lists converge to the root. Keeping a reference to the root node allows traversal to every node, making for easy cleanup of the tree.

Because the existence of visited position lists is evanescent, the overlapping nature of the lists is beneficial. In addition, the tree nodes are internally recycled, so across many board solutions the tree has very little demand from the runtime heap. This improves long term performance.

### Tracking Found Words

When solving a board, we aren't forming a list of found words. We are really forming a _set_ of found words. Finding the same word twice in the same board does not add to the word count or the score. To keep track of which words we have already found and to allow for fast storage and lookup, I originally implemented a hash set. In it I took advantage of the fact that every word in the dictionary has a unique node in the trie, each with a unique address. I used the address to hash each word.

This method was very fast (O(1) lookup time), but I liked the approach in [this blog](http://www.danvk.org/wp/2007-02-10/one-last-boggle-boost/). Instead of using a separate data structure to hold found words, mark them within the trie itself. Give each board a unique ID and store that within the trie for temporary persistence of which words have already been found.

This approach resulted in a half second speed up for one million solves (versus the hash set). It also provides an easy way to retrieve a list of found words after a board has been solved; recursively traverse the trie, building up words along the way, and print the word whenever you reach a node with the ID of the most recently solved board.

### The Algorithm

Once all the data structures have been set up, the algorithm for solving the board is quite simple. For each letter on the board, we begin traversing the board as a tree (building up our visited tree simultaneously) while also traversing the trie beginning at the root. At each board position, we check if the current trie position contains its letter in its children (using an iterative binary search). If it does, recurse to nearby letters.

At any point if we reach a trie node that terminates a word, we check the node for the current board's ID, which would indicate that the word has already been found in this board. If not, the word is new, so we increment the board's word count and add the word's score to the running total.

### Performance

Loading the word list, randomizing and solving 1,000,000 boards against the enable2k lexicon, and then destroying the data structures takes on average 44.2 seconds on my laptop. That's about **22,600** boards per second! It can also solve a 100x100 board in about 0.75 seconds.

## Maximizing Board Score

Now that we can solve thousands of boards quickly, we can set a goal: find the highest scoring grid of letters. Brute force is out of the question; there are far too many possible boards for analysis of each, even with our fast solver. So at this point we get to try out different optimization strategies with our giant search space.

Regardless of the strategy, the results of optimization are very dependent upon the list of words provided. I tested all of the strategies below against several lexicons; Enable2k (a free, standard English word list), TWL (Scrabble's tournament word list), and YAWL (Yet Another Word List). These lists are quite different from each other, so conclusions about a "best board" are not definitive.

There are also 'trimmed' word lists provided. These lists contain only words consisting of the most common letters. For board optimization, it is reasonable to assume the highest scoring board isn't going contain letters like 'j', so we can save a lot of time by eliminating such letters from the search space. The repository contains a small ruby program that trims word lists.

### Simulated Annealing

The [simulated annealing](http://en.wikipedia.org/wiki/Simulated_annealing) approach is modeled after the controlled cooling of a material to minimize its defects. In a nutshell, you take a random board and alter it slightly. If the altered board is better, keep it. If it is worse, measure how much worse it is. Accept the worse board with probability inversely proportional to how much worse the board is. This acceptance allows the algorithm to back out of local maxima and continue exploring the search space.

When the algorithm first starts, we want it to do a wide sweep of the search space. As it narrows in on a better neighborhood of boards, we want its wandering to be a more restrained. This is where the temperature parameter of simulated annealing comes into play. When the algorithm starts, we set the system at some temperature T. When choosing whether or not to accept a worse board, increase the probability proportional to T. As we analyze boards, we gradually decrease T until it reaches zero, at which point the algorithm halts. Effectively the algorithm starts out frequently accepting worse boards, but by the end it hardly ever accepts worse boards.

The most sensitive part of the algorithm is the equation for determining the probability of accepting a worse board. I crafted the following equation:

    P = exp(-D / (A * C * T))

Where 
*    P is the probability of accepting the altered board.
*    D is the difference in score between the current board and the altered board.
*    A is a constant representing the percentage of points lost by altering a board at maximum temperature at which the probability becomes 1/e. It is used to calibrate between points and probability. I've experimentally found it best at around 10% (At max temperature, a loss of 10% of points will be accepted about 37% of the time).
*    C is the score of the current board.
*    T is the current temperature.

With this equation, alterations that take away a significant portion of a board's score are very unlikely to be accepted, and alterations that take away a very small percentage of a board's score are very likely to be accepted. Acceptance rates over all decrease as temperature approaches zero.

### A Genetic Algorithm

A [genetic algorithm](http://en.wikipedia.org/wiki/Genetic_algorithm) mimics biology by evolving a solution by means of natural selection. I've tried a few versions to try to maximize the score that can be reached in the shortest amount of time.

My first approach was to mimic our own (human) style of evolution. I started by creating a random population of boards. I then ranked the boards by their score, which represents their fitness as an individual. I killed off the weaker half of the population, and then filled it back in by "breeding" new ones. I paired up high scoring boards, performed a crossover by randomly combining them, and added some possible mutations to the offspring.

This method found some good boards, but had some problems. The population tended to converge pretty quickly at a local maximum, so randomly combining boards didn't add any variation and stagnated search (this problem is essentially incest).

Because crossover is fairly ineffective in the domain of Boggle boards, I ditched it and instead modeled asexual reproduction. The premise is the same, but the killed off population is replaced by simply mutating the surviving individuals; no crossover is performed.

I also experimented with how much of the population to kill off. Killing off half is simple because you can mutate each of the survivors once to fill in the population again. To add more diversity to the search, however, you can keep, say, 20% of the population and fill in the 80% by repeatedly mutating the fittest 20%. This approach allows for more flexibility in the diversity of the population between generations.

An addition strategy I tried was to add multiple tiers of mutation to a population. Say we decide to keep 20% of the population, which we will call tier 1. We fill in the next 20% by mutating each of the boards in tier 1, and call these mutated boards tier 2. We fill in the next 20% (tier 3) by mutating tier 2. These boards will be further from the optimal tier than the previous tier. We continue this process until the population is back at its original size. The advantage to this method is that you get several levels of diversity in your population. You keep your best boards, you add some slightly changed ones, and some more generously changed ones. You can try to improve your best boards while simultaneously probing other further boards to potentially avoid local maxima.

### Going Meta

The genetic algorithm I implemented has several parameters:
-    The amount of mutation that occurs at each step
-    The percentage of fit boards to keep
-    The size of the population compared to how many generations the algorithm runs for

The success of the algorithm is very sensitive to these parameters. I had chosen these values through guesswork and light experimentation, but they could be chosen much more scientifically. In fact, the parameters themselves can be evolved by a second genetic algorithm.

I created a population of parameters, and ran a simpler version of the genetic algorithm on them. The fitness of the parameters is determined by running a couple instances of the board optimization algorithm with those parameters, and taking the average best score. This is very computationally expensive, since we're running generations of generations.

Evolving an empirically good set of parameters improved the performance of the algorithm, but I could never get it to outperform simulated annealing.

### Best Boards

I optimized boards according to three widely used lexicons. Enable2k is the most stringent, Scrabble's TWL is somewhere in the middle, and YAWL is the most permissive. Here are the best boards I've found:

<table>
<tr>
<th>Enable2k</th>
<td>
<pre>
p l s t 
e a i e 
r t n r 
s g e s 
Words: 1045
Score: 3625
</pre>
</td>
</tr>
<tr>
<th>TWL</th>
<td>
<pre>
a r e s 
s t a p 
e n i l 
d r e s 
Words: 1152
Score: 3701
</pre>
</td>
</tr>
<tr>
<th>YAWL</th>
<td>
<pre>
s r e s 
g t a p 
e n i l 
s r e s 
Words: 1414
Score: 4527
</pre>
</td>
</tr>
</table>

My Enable2k results agree with [danvk](http://www.danvk.org/wp/2009-08-04/solving-boggle-by-taking-option-three/) and my YAWL results agree with [Chuong Do](http://www.gtoal.com/scrabble/chuong_do/boggle.html).

### Algorithm Comparison

I ran each algorithm for a finite number of board solves against each lexicon. The table below shows the average of ten runs at 100,000 solves:

<table>
<tr>
<th></th>
<th>Simulated Annealing</th>
<th>Genetic Algorithm</th>
</tr>
<tr>
<th>Enable2k</th>
<td>3436</td>
<td>3249</td>
</tr>
<tr>
<th>TWL</th>
<td>3572</td>
<td>3156</td>
</tr>
<tr>
<th>YAWL</th>
<td>4333</td>
<td>3732</td>
</tr>
</table>

My simulated annealing implementation provides a better average score than my genetic algorithm implementation against each lexicon.

Comparing the average score found by the algorithm to the optimal score for the lexicon yields the following percent error:

<table>
<tr>
<th></th>
<th>Simulated Annealing</th>
<th>Genetic Algorithm</th>
</tr>
<tr>
<th>Enable2k</th>
<td>5.2</td>
<td>10.4</td>
</tr>
<tr>
<th>TWL</th>
<td>3.5</td>
<td>14.7</td>
</tr>
<tr>
<th>YAWL</th>
<td>4.2</td>
<td>17.6</td>
</tr>
</table>

Interestingly, simulated annealing is relatively unaffected by the change in lexicon versus the genetic algorithm. As the lexicons become more permissive, simulated annealing produces better boards using the same number of solves. The genetic algorithm, however, has trouble producing higher scoring boards against a more permissive lexicon.

The average running time (in seconds) for each of these tests were as follows:

<table>
<tr>
<th></th>
<th>Simulated Annealing</th>
<th>Genetic Algorithm</th>
</tr>
<tr>
<th>Enable2k</th>
<td>50.3</td>
<td>46.3</td>
</tr>
<tr>
<th>TWL</th>
<td>52.1</td>
<td>47.4</td>
</tr>
<tr>
<th>YAWL</th>
<td>60.8</td>
<td>56.6</td>
</tr>
</table>

The genetic algorithm finishes running more quickly than simulated annealing. The reason for this lies in the fact that solving a board is not a constant time operation. Boards with higher scores require more traversal of the data structures, and thus take longer to solve. The shorter running time of the genetic algorithm tells us, then, that more of its search is against lower-scoring boards.

### Future Challenges

Both optimization algorithms are very configurable. Simulated annealing is affected by the acceptance constant I called A in the acceptance probability equation above. The genetic algorithm is affected by the choice of population size. Both algorithms are affected by the mutation rate; when slightly altering a board, how different should it be on average?

I've tweaked these parameters through experimentation to arrive at a configuration that performs well. It would be nice, however, to have more confidence that the parameters result in the strongest optimization algorithm for this problem. It is likely that there are different optimal constants for each lexicon, even. I'd like to treat the problem of finding algorithm parameters as its own optimization problem. Perhaps a set of simulated annealing parameters could be treated as a chromosome, and a genetic algorithm could be used to evolve an optimal simulated annealing algorithm for optimizing board score... These ideas sound fun but they require a lot of computing time, so I'll have to put them off for now.

### References
These folks have made optimized boggle solvers and written about their search for dense boggle boards. Their research inspired my own investigation.
-   [danvk](http://www.danvk.org/wp/category/boggle/)
-   [Chuong Do](http://www.gtoal.com/scrabble/chuong_do/boggle.html)
-   [JohnPaul Adamovsky](http://pages.pathcom.com/~vadco/deep.html)
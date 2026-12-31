<H3>ENTER YOUR NAME- Logesh.N.A</H3>
<H3>ENTER YOUR REGISTER NO-212223240078</H3>
<H3>EX. NO.8</H3>
<H3>DATE: 27/08/2026</H3>
<H1 ALIGN =CENTER>Implementation of Semantic Analysis</H1>
<H3>Aim: to perform Parts of speech identification and Synonym using Natural Language Processing (NLP) techniques. </H3> 
 <BR>
<h3>Algorithm:</h3>
1. Import NLTK and WordNet.<br>
2. Download the required NLTK resources.<br>
3. Get a sentence from the user.<br>
4. Split the sentence into individual words.<br>
5. Identify the part of speech of each word.<br>
6. Find the synonyms and antonyms using WordNet.<br>
7. Display the words, their parts of speech, synonyms and antonyms.

### PROGRAM

``` python
import nltk
import re
from nltk.corpus import wordnet

nltk.download('wordnet')
nltk.download('averaged_perceptron_tagger_eng')
nltk.download('averaged_perceptron_tagger')

sentence = input("Enter a sentence: ")
words = re.findall(r"\b[\w']+\b", sentence)

for word, tag in nltk.pos_tag(words):
    print("\nWord:", word, "| POS:", tag)

    pos = {'J': 'a', 'V': 'v', 'N': 'n', 'R': 'r'}.get(tag[0])
    if not pos:
        continue

    synsets = wordnet.synsets(word, pos=pos)
    synonyms = {l.name() for s in synsets for l in s.lemmas()}
    antonyms = {a.name() for s in synsets for l in s.lemmas()
                for a in l.antonyms()}

    print("Synonyms:", synonyms)
    print("Antonyms:", antonyms)
```
<H3>Output</H3>

<img width="1060" height="270" alt="image" src="https://github.com/user-attachments/assets/07bbf7ca-e598-49dd-8238-8970757b5ff0" />


<H3>Result:</H3>
Thus ,the program to perform the Parts of Speech identification and Synonymis executed sucessfully.

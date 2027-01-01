# readable_bible

The Readable Bible: all 66 books, shortened to their key parts and laid out in LaTeX, with family trees, maps and charts in place of long lists.

The text is adapted from the Berean Standard Bible (public domain, [berean.bible](https://berean.bible)): many verses are left out and some are shortened. It is not an official edition of that translation.

## Read it on a Kindle or phone

The e-books are called *The Uncluttered Bible*, by The Assembler. They are free:

- [Old Testament](https://github.com/TheAssembler1/readable_bible/raw/main/ebooks/uncluttered-bible-old-testament.epub) (EPUB, 3 MB)
- [New Testament](https://github.com/TheAssembler1/readable_bible/raw/main/ebooks/uncluttered-bible-new-testament.epub) (EPUB, 1 MB)

For a Kindle, download a file and share it to the Kindle app, or upload it at [amazon.com/sendtokindle](https://www.amazon.com/sendtokindle). Other e-book apps open the files directly.

## Building a book

Each folder is a complete project that compiles by itself with pdfLaTeX:

```
cd 01-genesis
latexmk -pdf main.tex
```

On Debian or Ubuntu the packages needed are `texlive-latex-extra texlive-fonts-extra texlive-fonts-recommended texlive-pictures cm-super latexmk`.

To use Overleaf, zip one book's folder and choose New project > Existing project (.zip).

## Inside each folder

- `main.tex`: the book's order of parts and passages
- `front/`: the cover and the page before the text
- `chapters/`: the text, one file per passage
- `figures/`: trees, maps and charts, in books that have them
- `style/readable.sty`: the design (a few books have their own small adjustments)

## Old Testament

1. [Genesis](01-genesis/)
2. [Exodus](02-exodus/)
3. [Leviticus](03-leviticus/)
4. [Numbers](04-numbers/)
5. [Deuteronomy](05-deuteronomy/)
6. [Joshua](06-joshua/)
7. [Judges](07-judges/)
8. [Ruth](08-ruth/)
9. [1 Samuel](09-1-samuel/)
10. [2 Samuel](10-2-samuel/)
11. [1 Kings](11-1-kings/)
12. [2 Kings](12-2-kings/)
13. [1 Chronicles](13-1-chronicles/)
14. [2 Chronicles](14-2-chronicles/)
15. [Ezra](15-ezra/)
16. [Nehemiah](16-nehemiah/)
17. [Esther](17-esther/)
18. [Job](18-job/)
19. [Psalms](19-psalms/)
20. [Proverbs](20-proverbs/)
21. [Ecclesiastes](21-ecclesiastes/)
22. [Song of Songs](22-song-of-songs/)
23. [Isaiah](23-isaiah/)
24. [Jeremiah](24-jeremiah/)
25. [Lamentations](25-lamentations/)
26. [Ezekiel](26-ezekiel/)
27. [Daniel](27-daniel/)
28. [Hosea](28-hosea/)
29. [Joel](29-joel/)
30. [Amos](30-amos/)
31. [Obadiah](31-obadiah/)
32. [Jonah](32-jonah/)
33. [Micah](33-micah/)
34. [Nahum](34-nahum/)
35. [Habakkuk](35-habakkuk/)
36. [Zephaniah](36-zephaniah/)
37. [Haggai](37-haggai/)
38. [Zechariah](38-zechariah/)
39. [Malachi](39-malachi/)

## New Testament

40. [Matthew](40-matthew/)
41. [Mark](41-mark/)
42. [Luke](42-luke/)
43. [John](43-john/)
44. [Acts](44-acts/)
45. [Romans](45-romans/)
46. [1 Corinthians](46-1-corinthians/)
47. [2 Corinthians](47-2-corinthians/)
48. [Galatians](48-galatians/)
49. [Ephesians](49-ephesians/)
50. [Philippians](50-philippians/)
51. [Colossians](51-colossians/)
52. [1 Thessalonians](52-1-thessalonians/)
53. [2 Thessalonians](53-2-thessalonians/)
54. [1 Timothy](54-1-timothy/)
55. [2 Timothy](55-2-timothy/)
56. [Titus](56-titus/)
57. [Philemon](57-philemon/)
58. [Hebrews](58-hebrews/)
59. [James](59-james/)
60. [1 Peter](60-1-peter/)
61. [2 Peter](61-2-peter/)
62. [1 John](62-1-john/)
63. [2 John](63-2-john/)
64. [3 John](64-3-john/)
65. [Jude](65-jude/)
66. [Revelation](66-revelation/)

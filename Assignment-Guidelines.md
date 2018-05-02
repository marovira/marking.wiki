# Assignment Guidelines
In order to make assignments that work with the script, it is important to understand that the script is designed to diff the student's output against the provided sample output. This means that **any** differences (be they whitespace, spelling, capitalization, new lines, etc) will be caught and displayed as errors. With this in mind, the following guidelines are given:

* (For Java only): the students **must not** open more than one Scanner object per input file. Any more than this causes crashes in the script.
* Make sure the students have a sample output for their assignments. Furthermore, it is very important that the output be as simple as possible. As an example consider the following:

```
S O M E  N I C E  H E A D E R
```
This text contains several spaces between each word, which will make the students prone to making mistakes when transcribing into their code. Consider instead the following alternative:

```
Some Nice Header
```

This is simpler and less error-prone. Whenever generating output for the assignment, ask yourself this: would you be able to successfully recreate the output with *very* little effort? If so, then it's probably right for the students. If you find yourself having to count spaces or tabs, or any other character, reconsider the output.

* While not necessary, especially if the previous point applies, it may help students to have a sample output where spaces are visible. Consider then the following convention:

```
Here.spaces.are.represented.as.dots$
And.new.lines.are.presented.as.$.symbols$
Tabs.can.be.presented.with@.or.something.equivalent
```

* Whenever dealing with file I/O (in particular writing to files) please make sure that **exactly** one of the following applies:

  1. The output to the students is *only* in the output file. There is no output to stdout.
  2. The output to stdout happens *before* the file is written.
  3. The output to stdout happens *after* the file is written.

In general, it is advised that option 1 is used over the rest. The reason is that the students may output to stdout and the file in any order they wish. While this will work for them, at the time of marking it complicates things. In order to "see" what the student is sending to the file, the marker will essentially replace calls to write to the file with calls to write to stdout, thereby sending all of the output to stdout. This means that if the students are asked to output to both in any order, interpreting the diff becomes a lot more cumbersome.
# Using the Script
## Before you begin
Make sure that both you and the prof have agreed on the marking rubric for the assignment. You should also have all the material for grading ready. This can include:

* testing input file,
* master output file,
* any files the assignments need to read,
* any auxiliary code files, etc.

Once you have all the materials required, then you are ready to begin marking.

## Setting things up
Make sure that you have:

* Python 3.5+,
* a text editor (such as Vim, Notepad++, or similiar)

Once you have all of the required programs installed, download (or clone) the repository. Next, go to connex and download the assignment bundle. Make sure that the following are ticked **prior to downloading:**

* Student submission attachment(s)
* Grade file in CSV format.

## Making the .ini file
It is recommended that the first time that you run the script you do the following:

```bash
python marking.py -g
```

This will generated a sample .ini file. Take a look at it and modify it to suit your needs. The file is fully documented with everything that you will need. A thing worth noting is that all paths specified in the file must be either relative to the ini file itself, or absolute.

## Marking
Once you have everything setup, then simply invoke the script as follows:

```bash
python marking.py -c /path/to/ini/file
```
And away you go! As soon as you are done, the script will populate the grades.csv file and will generate the comments.txt files for each student. You can then upload the whole bundle to connex and release the grades. To upload, simply make sure that the following options are checked:

* Grade file in CSV format,
* Feedback comments.
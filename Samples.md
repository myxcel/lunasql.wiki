### Hello, World
```sql
/**
 * Simple Hello World example
 */
 
print "Hello, World!"
 
-- or

def name World
print "Hello, $name"
```
---

### Console demo
Written in my console :smile:

![lunasql-console](https://user-images.githubusercontent.com/49269682/198969424-209eab53-0368-4510-a82b-d3c96f3f5c93.png)

```
... et voilà
```
---

### Macro definition example
Written in [JEdit](http://www.jedit.org) with LunaSQL highlight settings

![lunasql-defmacro](https://user-images.githubusercontent.com/49269682/198969337-4bcce3b4-d6a3-49ec-88f7-cc4cdf4f1927.png)

---

### Fruits counter macro
```sql
/*
 * Macro example
 *
 * Definition of a fruit counter macro (with embbeded SQL command) and its documentation
 * Let's imagine a table TB_FRUITS with 6 records 'banana', 8 records 'apple'
 */
 
-- This version outputs a string
defmacro count-fruit {type} {
  print "Number of $type(s): $[SELECT count(*) FROM TB_FRUITS WHERE TYPE='$type']"
} "
  Fruit counter for a given type <type>.
  "

-- Usage
count-fruit banana
-- outputs: Number of bananas: 6

-- This version returns a number for later usage
defmacro count-fruit {type} {
  return $[SELECT count(*) FROM TB_FRUITS WHERE TYPE='$type']
} "
  Fruit counter for a given type <type>.
  "

-- Usage
print "Number of apples: $[count-fruit apple]"
-- outputs: Number of apples: 8
```
---

### Fruits iterator
```sql
/*
 * Loop for example with query
 *
 * Loop over a fruits list in a file (a number per line) and outputs a message
 * Let's imagine a table TB_FRUITS with fields ID, NAME, SIZE
 */

-- IDs in file fruits.dat, reading each id
file eachln fruits.dat { arg id
  -- lookup the name and the size (cm) of the fruit in database
  for -qn [SELECT NAME, SIZE FROM TB_FRUITS WHERE ID=$id] {
    if [$SIZE > 10] {  -- i.e. size > 10cm
      print "the fruit $NAME is quite big, $SIZE cm!"
    }
  }
}
```
---

### List a directory macro
```sql
/*
 * Macro example
 *
 * Definition of a directory file lister macro (like 'dir' command) and its documentation
 *
 * defmacro is a macro which defines macros. It takes here 4 arguments: the name of the
 * new macro (list-dir), its armuments (here between [] because optional), the body of the
 * macro and the doc to be diplayed by the command: help list-dir
 */

defmacro list-dir {[pattern .*]} {
  print "$[str rpad File 30]  Dir?         Size"
  print $<'-'*50>
  for f $[file glob . $pattern] {
    print "$[str rpad $f 30]  $[file dir? $f]    $[str lpad $[file size $f] 12]"
  }
} "
  Liste les fichiers du répertoire courant et leur taille
   Usage : list-dir [pattern]
   <pattern> : patron regexp de fichiers, par défaut : .*
   Exemple : obtenir la liste des fichiers ne commençant pas par '.' :
     list-dir ^"^[^.].*^"
  "


/* 
Example usages : 

SQL> list-dir
File                            Dir?         Size
--------------------------------------------------
test.sql                        0              479
src                             1             4096
build.xml                       0             3533
dist                            1             4096
plugins                         1             4096
test.dat                        0               30
todo.txt                        0              684
init.sql                        0              212
tests                           1             4096
.settings                       1             4096

SQL> list-dir t.*
File                            Dir?         Size
--------------------------------------------------
test.sql                        0              479
test.dat                        0               30
todo.txt                        0              684
tests                           1             4096
*/
```
---

### PL Features sample
```sql
/*
 * SQL File to illustrate some of LunaSQL commands equivalent of PL features.
 */

-- Test of existance of MYTABLE global variable
if !$[def -d MYTABLE] {
  exit -1 "MYTABLE variable not set!"
}

-- Turning on exit on errors
opt :EXIT_ON_ERR 1
opt :ON_ERROR {
  print "There was an error : $err_msg"
  -- you can do more error handling (logging, safe closing resources...)
}
print "$<n>Loading up a table named '$MYTABLE'..."  -- $<n> substitutes to new line
CREATE TABLE $MYTABLE (
    i int,
    s varchar
)

/* Insert data with a foreach loop.
   These values could be from a read of another table or from variables
   set on the command line like
*/
print "Inserting some data int our new table (you should see 3 row update messages)"
for value [12 22 24 15] {
  -- at each loop the local variable $value represents the ith value of the array
  if [$value > 23] {
    print "Skipping $value because it is greater than 23"
    next
    print "You will never see this line, because of 'next'"
  }
  INSERT INTO $MYTABLE VALUES ($value, 'String of $value')
  
  if [$value > 30] {
    break
    print "You will never see this line, because of 'break'"
  }
}

/* Storing the return value of a SELECT statement in a variable
*/
print "We are saving the max value for later"
def themax $[SELECT MAX(i) FROM $MYTABLE]   -- You won't see query output here
                                            -- because the statement is embebbed.
-- if the query fails, :EXIT_ON_ERR 1 makes the script to exit
if [$themax == 0] {
  print "Something was wrong during with the INSERT statement"
  exit -2
}

/* Now the results of our work
*/
print "$<n>Results:"
SELECT * FROM $MYTABLE
print "Max value is $themax"

print "$<n>Everything worked fine."
```
---

### Challenge for a real demo
```sql
/**
 * Challenge for a demo of LunaSQL:

 * Make a callable command which takes as argument a list of studies and a
 * dictionary of options, and treats the studies as follow:
 * - if the creation date is after a threshold date, the patients included in
 *   the study are updated to open and a service result is added to the patient
 * - if not, the study is deleted
 * Features : dict options arguments, logging, documentation
 */

need 4.9
opt -l :EXIT_ON_ERR 1   -- we exit on error

/**
 * macro updateStudies
 * @param fileName the file containing the studies numbers
 *                 precondition : the file must exist
 * @param options  a dictionary with options keys:
 *                 fromDate: treatment threshold date, or this year if empty
 *                 logFile : log file name, or no log if empty
 */
defmacro updateStudies {fileName [options] / { $[file exists? $fileName] }} {
  use sys   -- for logging functions

  -- Options et locals
  def -l optFromDate  $[dict get $options fromDate 01/01/$[time now 'yyyy']]
  def -l optLogFile   $[dict get $options logFile]
  def -l studyDelCount,patientUpdCount 0 0

  -- Creating  logging
  def -l islog $(optLogFile#empty?)
  if $islog { log-new $optLogFile }

  -- Iterate on file : 1 study number per line
  for -f studyNumber $fileName {
    -- check the validity of the line with regexp
    if !$(studyNumber/\d+) { error "Invalid study number : $studyNumber" }

    -- getting the study as a dictionary
    def -l study $[seek SELECT * FROM STUDIES WHERE ID = $studyNumber]
    -- checking study  creation date
    if $[time diff $optFromDate $(study,CREATION_DATE)]>=0 {
      -- we now iterate on SELECT statment as a cursor
      for -q [SELECT * FROM PATIENTS WHERE STUDY_ID = $studyNumber] {
        def -l patientNumber    $col1 -- NUM
        -- updating state to 'open'
        UPDATE PATIENTS SET STATE = 'O' WHERE ID = $patientNumber
        if $islog { log "Patient updated : $patientNumber" }
        void $(patientUpdCount#inc!)
        -- inserting service 'result' for this patient (date now, amount 100.0)
        INSERT INTO SERVICES VALUES(null,
            $patientNumber, 'result', 'a', NOW(), 100.0, 'O')
      }
    } else {
      -- Deleting this study
      DELETE FROM STUDIES WHERE ID = $studyNumber
      if $islog { log "Study deleted : $studyNumber" }
      void $(studyDelCount#inc!)
    }
  }

    -- Closing logging and report
  if $islog { log-end $optLogFile }
  print "$studyDelCount studies deleted, $patientUpdCount patients updated"
} "
  Updates the patients and insert services of a list of studies supplied in a
  file according to a treatment threshold date.
  Arguments
    fileName : the file containing the studies numbers
    options  : a dictionary with options keys fromDate, logFile
  Examples
    updateStudies list-studies.txt {
      fromDate : 01/01/2017
      logFile  : updateStudies.log
    }
  "

-- Run the macro
updateStudies studies.txt   -- traitment of studies of this year
updateStudies studies.txt {
    fromDate: 01/01/2017
    logFile: updateStudies-190105.log
}
-- Documentation
help updateStudies
```
---

### A demo in bioinformatics :smirk:
```sql
/**
 * Bioinformatics/base count challenge
 * https://rosettacode.org/wiki/Bioinformatics/base_count
 *
 * Given a string representing ordered DNA bases, do:
 * "Pretty print" the sequence followed by a summary of the counts of each of
 * the bases (A, C, G, and T) in the sequence, and print the total count of each
 * base in the string.
 */

-- set here the DNA input sequence
def -l dnaInput "
CGTAAAAAATTACAACGTCCTTTGGCTATCTCTTAAACTCCTGCTAAATG
CTCGTGCTTTCCAATTATGTAAGCGTTCCGAGACGGGGTGGTCGATTCTG
AGGACAAAGGTCAAGATGGAGCGCATCGAACGCAATAAGGATCATTTGAT
GGGACGTTTCGTCGACAAAGTCTTGTTTCGAGAGTAACGGCTACCGTCTT
CGATTCTGCTTATAACACTATGTTCTTATGAAATGGATGTTCTGAGTTGG
TCAGTCCCAATGTGCGGGGTTTCTTTTAGTACGTCGGGAGTGGTATTATA
TTTAATTTTTCTATATAGCGATCTGTATTTAAGCAATTCATTTAGGTTAT
CGCCGCGATGCTCGGTTCGGACCGCCAAGCATCTGGCTCCACTGCTAGTG
TCCTAAATTTGAATGGCAAACACAAATAAGATTTAGCAATTCGTGTAGAC
GACCGGGGACTTGCATGATGGGAGCAGCTTTGTTAAACTACGAACGTAAT
"

-- set here the pretty print base count per line
-- it is good to choose a multiple of 3 (mRNA codon size)
def -l printSize   60

def adenineCount,cytosineCount,guanineCount,thymineCount  0 0 0 0
def invalidCount,printedIndex,totalCount  0 0 0

def -l dnaRaw $[str replace $dnaInput `\s` ""]

def -l printDnaRange {
  arg index count
  print " $[str lpad $index 4] :  $[str substr $dnaRaw $index:$count]"
}

print "Sequence:$<n>"

for base $[str split $dnaRaw ""] {
  if [$(totalCount#inc!) % $printSize == 0] {
    printDnaRange $printedIndex $totalCount
    def printedIndex $totalCount
  }

  case $base ^
      A { . $(adenineCount#inc!) } ^
      C { . $(cytosineCount#inc!) } ^
      G { . $(guanineCount#inc!) } ^
      T { . $(thymineCount#inc!) } ^
   else { . $(invalidCount#inc!) }
}

if [$printedIndex < $totalCount] {
  printDnaRange $printedIndex $totalCount
}

print "
Base Count:

    A :  $adenineCount
    C :  $cytosineCount
    G :  $guanineCount
    T :  $thymineCount
$[$invalidCount > 0 ? '  ERR :  $(invalidCount)\n' : '']
 Total:  $totalCount"

undef adenineCount cytosineCount guanineCount thymineCount
undef invalidCount printedIndex totalCount
return


/* Output:
Sequence:

    0 :  CGTAAAAAATTACAACGTCCTTTGGCTATCTCTTAAACTCCTGCTAAATGCTCGTGCTTT
   60 :  CCAATTATGTAAGCGTTCCGAGACGGGGTGGTCGATTCTGAGGACAAAGGTCAAGATGGA
  120 :  GCGCATCGAACGCAATAAGGATCATTTGATGGGACGTTTCGTCGACAAAGTCTTGTTTCG
  180 :  AGAGTAACGGCTACCGTCTTCGATTCTGCTTATAACACTATGTTCTTATGAAATGGATGT
  240 :  TCTGAGTTGGTCAGTCCCAATGTGCGGGGTTTCTTTTAGTACGTCGGGAGTGGTATTATA
  300 :  TTTAATTTTTCTATATAGCGATCTGTATTTAAGCAATTCATTTAGGTTATCGCCGCGATG
  360 :  CTCGGTTCGGACCGCCAAGCATCTGGCTCCACTGCTAGTGTCCTAAATTTGAATGGCAAA
  420 :  CACAAATAAGATTTAGCAATTCGTGTAGACGACCGGGGACTTGCATGATGGGAGCAGCTT
  480 :  TGTTAAACTACGAACGTAAT

Base Count:

    A :  129
    C :  97
    G :  119
    T :  155

 Total:  500
*/
```
---

### Signed luna script
```sql
/*
 * Signed sample script
 *
 * From the 4.9 version on, scripts can be digitally signed using Ed25579 keys.
 * The signature verification is performed before running the script, according to
 * the security policy defined in configuration.
 *
 * Public key and signature timestamp are embbeded into the signature (102 bytes).
 * The signature bytes can then be written in a detached file, or appended to the
 * signed script (as done below).
 */

need 4.9   -- anyway, for previous versions, no signature is checked!

/*
 * Say hello to the Dame!
 * @param name the Dame's name
 */
defmacro greetings {name} {
  print "Hello, $(name)! How are you?"
} "
  Say hello!
  "

-- main macro
def -l main {
  greetings "Madame"
}

main


/* $$ BEGIN SIGNATURE $$
b44KLUzfsfaIatVpkCDFH3ONnoZvMnAZn7vDsJDzI9ABd5z6s6wIOstcx6QfqCi6ajMj
rMbuCJcwKWtsTplkiDx/4UQgPtReEKvogWfjsxG/nDzSlcsli44zMHhb4NgnvFKyw60P
 * $$ END SIGNATURE $$ */
```
---

### A few quick macros benchmarks
```sql
/*
 * Some quick benchmarks
 *
 * We would like to know if the use of local variables in functions or the use
 * of the command ARG (which declares local variables based on local arg1...)
 * increase the execution time of a function.
 * NOTE: the ms results and conclusions are only indicative
 */

/*
 * iter: iterate 300 times the function <func> and output the execution time
 */
defmacro iter {name func} {
  time init
  for -r i 300 func
  print "$name : $[time chron]"
}

/*** 1) Does the use of $arg1, $arg2 increase the execution time? ***/

/*
 * facto1: call <iter> on an anonymous function which computes the product of
 *  a range of [1..n] numbers with method 'reduce'
 */
defmacro facto1 n:int {
  iter facto1 {
    list reduce $[list range 1:$(n%+1)] { $arg1 * $arg2 }
  }
}

/*
 * facto2: call <iter> on an anonymous function which computes the product of
 *  a range of [1..n] numbers with method 'join' then 'eval'. Is it faster?
 */
defmacro facto2 n:int {
  iter facto2 {
    eval $[list join $[list range 1:$(n%+1)] *]
  }
}

/*
 * Let's run these two macros <facto1> and <facto2> and see which one is faster!
 */
facto1 20	  -- 116 ms
facto2 20	  --  32 ms

/*
 * --> the use of local variables is much slower
 */


/*** 2) Does the use of ARG increase the execution time? ***/

/*
 * apply1: create a new range by applying a double fonction on a range of
 * [1..n] numbers; the fontion doesn't use ARG, only normal local variables
 */
defmacro apply1 n:int {
  iter apply1 {
    list apply $[list range $(n%+1)] { $arg1*2 }
  }
}

/*
 * apply2: create a new range by applying a double fonction on a range of
 * [1..n] numbers; the fontion uses ARG, in addition to normal local variables
 */
defmacro apply2 n:int {
  iter apply2 {
    list apply $[list range $(n%+1)] { arg a; $a*2 }
  }
}

/*
 * Let's run these two macros <apply1> and <apply2> and see which one is faster!
 */
apply1 20	  -- 75 ms
apply2 20	  -- 86 ms

/*
 * --> the use of ARG instead of normal local variables is slightly slower
 */
```
---
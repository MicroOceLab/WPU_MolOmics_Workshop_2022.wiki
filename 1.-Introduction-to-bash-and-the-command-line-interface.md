# Command-line interface

After opening your virtual machine (VM), you can open the terminal window/command-line by doing one of the following:
* Press Ctrl+Alt+T, or
* Right-click anywhere on the Desktop (or any space on an open folder), then click "Open in Terminal"

**# INSERT OPENING TERMINAL IMAGE**

Once the terminal has been opened, you will see a similar interface to the one shown below.

**# INSERT COMMAND-LINE INTERFACE IMAGE**

Described below are the fields that we see in the terminal window.

* `SEED@VM` - [username]@[hostname]
* `~/Desktop` - path or working directory
* `$` - symbol; typically `$` or `%` for a normal user

_In many discussions regarding the command-line (as well as in this resource), you will likely see that commands and outputs might be written in a similar manner to the one below._

```
$   command
output
```

_This simply means that the text_ (`command`) _after the_ `$` _symbol is an input to the terminal while the line without the_ `$` _symbol is an output. This notation will be shown repeatedly in the next pages and topics, so take note of it._ 😉  

<br/>

# Some bash concepts

This section introduces some of the basic bash concepts that would likely help in understanding how to construct simple commands. This will explore some of the basic syntactic rules only. If you are looking for a more detailed discussion, check out the [bash manual](https://www.gnu.org/software/bash/manual/bash.html) <br/><br/>

## Shell operation
Once the shell has received the input from the user (either through a script or through the terminal), it performs several steps before it is able to give us what we want. These steps are outlined below:
1. Reads input
2. Breaks down input into words and operators. These words and operators are treated as the "meaningful" and single units of the input, and are collectively called tokens.
3. Processes these tokens
4. Performs shell expansions
5. Performs any necessary redirections
6. Executes the command
7. Optionally waits for the command to complete and collects its exit status

Too many jargons, eh? 😵 To put it simply, what bash does is first, deconstruct your input command into individual units, second, process these units based on some special symbols and syntactic rules, and third, execute it. We're still about to discuss some of these things in the next sections so if you're confused, it's alright. You could always scroll back in this section. ☺️ 
<br/>

## Shell parameters
### Variables

According to the [bash manual](https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameters), "a _parameter_ is an entity that stores values". A _variable_, on the other hand, is a _parameter_ with a _name_ designated to it. To assign a variable some _value_, we can simply use the syntax below. This value could be a string (a sequence of characters), a number, or nothing. 

```
$   name=value
```

### Positional parameters

A _parameter_ could also be a _positional parameter_; they are basically the values you indicate after typing the command (or script) in the terminal. They could be referenced using their numerical position starting from 1.

For instance, suppose we want to create a text file named `some file.txt`. The touch command helps us accomplish this task, however, running the command below results in two files: `some `and `file.txt`

```
$   touch some file.txt
```
<br/>

This is because when bash breaks down the input text (see [word splitting]()), it recognizes two positional parameters namely: `some` and `file.txt`. To remedy this, we could simply enclose these two in a pair of quotation marks so that bash considers them as a single positional parameter. Easy, right? 💪 

```
$   touch "some file.txt"
```

### Special parameters

There are also _special parameters_ in bash. You could reference these parameters but you could not assign values to them. Each of these _special parameters_ has unique properties that we won't be discussing in detail. Listed below are brief descriptions of some of these _special parameters_

1. `*` - when quoted, expands the positional parameters into a single word
2. `@` - quite similar to `*`; when quoted, expands the positional parameters into separate words
3. `#` - expands to the number of positional parameters

There are more quirks to what is shallowly described above. So, if you want to learn more about these special parameters, go [here](https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameters). 📚 <br/><br/>


## Shell expansion
If we recall earlier, after the shell breaks down the input into tokens, the next step it does is shell 🐚 expansion. There are different types of shell expansions and bash performs these in the same order listed below.
1. Brace expansion
2. Tilde expansion
3. Parameter expansion
4. Arithmetic expansion
5. Command substitution
6. Word splitting
7. Filename expansion

Let's go through each of this one by one. 
<br/><br/>

### Brace expansion

This expands the inside of a pair of curly brace (`{ }`) to generate arbitrary strings. For example, we can quickly create files with filenames from `my_file_1.txt` to `my_file_5.txt`.

```
$   touch my_file_{1..5}.txt
```
<br/>

The `..` symbol within the `{ }` tells bash to expand to the range of values. This could be applied to letters as well!

```
$   touch your_file_{a-c}.txt
```
<br/>

If you want to indicate specific values instead of a range, we can separate these values using a comma.

```
$   touch {juan,maria,jose}_file.txt
```

### Tilde expansion

This simply expands the tilde (`~`) symbol to the `$HOME` variable.

```
$   echo ~
/home/username
```

### Parameter expansion

The `$` symbol expands a parameter name/variable to its corresponding value.

```
$   name1=juan
$   echo $name
juan
```
<br/>

Sometimes, you may want to add some characters before or after the referencing of the variable. To protect the variable, we can enclose it in curly braces. You may be asking, "what does "protecting the variable" mean?" For instance, if we want to append the text `_dela_cruz` to the variable `name1`, we can't do it as shown below because bash would refer to a variable named `name1_dela_cruz`.

```
$   echo $name1_dela_cruz
```
<br/>

For bash to correctly expand the variable `name1` and append `_dela_cruz`, we do as shown below.

```
$   echo ${name1}_dela_cruz
juan_dela_cruz
```
<br/>

There are cool functionalities that allow us to manipulate how a parameter is expanded as well and we will discuss a couple of them.

1. `${parameter#word}` and `${parameter##word}` - deletes the shortest matching pattern (for `#`) or the longest matching pattern (for `##`) of the word to the parameter starting from the beginning of the expanded value of the parameter. Quite wordy 😵. Anyway, it's best to see how this works with an example.

```
$   echo ${PWD}
/home/username/tutorial_folder
```
<br/>

The command above prints out the working directory whose value is stored inside the `PWD` variable. Running the command below deletes `/home/username/` and retains only the `tutorial_folder`. 

```
$   echo ${PWD##/home/username/}
tutorial_folder
```

In this scenario using `${PWD##/home/username/}` or `${PWD#/home/username/}` would yield the same result since the exact pattern (_word_) is specified. However, when paired with [wildcards](), we can use it in a more flexible manner.
<br/>

2. `${parameter%word}` and `${parameter%%word}` - these two are similar to the previous ones, but the difference is it searches for patterns starting from the end of the expanded value of the parameter. The example below prints out the filename, stored in the variable _fname_, but without its file extension.

```
$   fname=sample_a.fastq
$   echo ${fname%%.fastq}
sample_a
```

### Arithmetic expansion

This type of expansion allows us to perform arithmetic operations to our variables. The notation to do an arithmetic expansion is `$((expression))`. Let's see an example.

```
$    num=23
$    echo "the new number is" $((num+12))
the new number is 35
```

### Command substitution

The output of a command replaces the command itself. The notation to do an arithmetic expansion is `$(command)`. One possible use of this is storing the output of a command to a variable which you might use later on.

```
$    var1=$(date)
$    echo $var1
Sat Oct 22 14:34:46 +08 2022
```

### Word splitting

Separates the results of the previous expansions that are unquoted into _words_ (individual units) using the IFS value(s) as field separator. Default values for IFS are spaces, tabs, and newlines. The example in the [positional parameter](link) section demonstrates how this works.
<br/><br/>

### Filename expansion

Bash looks for `*`, `?`, and `[]` in each _word_. When these symbols are found in and are unquoted, they are treated as patterns.

* `*` matches with none or multiple characters. Example

```
$   touch some_file_{a..b}{1..3}.txt
$   echo some_file*
some_file_a1.txt some_file_a2.txt some_file_a3.txt some_file_b1.txt some_file_b2.txt some_file_b3.txt
```
<br/>

* `?` matches with one character only. Example: 

```
$   echo some_file_a?.txt
some_file_a1.txt some_file_a2.txt some_file_a3.txt
```
<br/>

* `[]` matches with a specified set of characters. Example: 

```
$   echo some_file_b[1,3].txt
some_file_b1.txt some_file_b3.txt
```
<br/>

We know this may be an overload of information for some of the readers, however, hopefully this builds the basic foundation for the subsequent topics and bash in general. ☺️ Let's now proceed to the next topic! Click the following link to learn about some of the [basic bash commands]().
# Lizard

Tool for **metrics measurement**, especially useful to us for (cyclomatic) complexity comptutation.

## Installation

`pip install lizard``

## Usage and useful option

lizard [option] [PATH OR FILE]

- `-l` choose to consider only a certain language (i.e. java, python), default: every language.
- `-C` set the threshold for the cyclomatic complexity (i.e. 10) deafult: 15
- `-L` set the threshold for the lenght (i.e. 500) default: 1000

[Reference for Lizard](https://pypi.org/project/lizard/)

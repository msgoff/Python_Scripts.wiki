Useful tools 
https://share.coursera.org/wiki/index.php/Third-party_Tools#MOOC_directories



rest apis

Nov. 10, 2015, 3 p.m.

http://www.programmableweb.com/

http://apigee.com/about/pricing/apigee-edge-pricing-features

https://www.getpostman.com/#signin

Document Analysis

Nov. 10, 2015, 4:37 p.m.

import numpy as np
import pandas as pd
import nltk
from bs4 import BeautifulSoup
from sklearn import datasets
import numpy as np
import re

d3js ipython

Nov. 10, 2015, 6:39 p.m.

d3js ipython

Information theory

Nov. 10, 2015, 7:28 p.m.

Lecture information theory
https://www.youtube.com/watch?v=BCiZc0n6COY

heroku

Nov. 11, 2015, 12:06 p.m.

linunx
install heroku toolbelt
wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
heroku git:clone -a myapp

heroku git:remote -a

To add your Heroku application as a remote in your git repository, use the following command:
git remote add heroku-remote git@heroku.com:project.git
Where project.git is your heroku application, and heroku-remote the name you want for the remote, in my case I usually have several remotes, one for production, staging and dev

Linux install

Nov. 11, 2015, 4:17 p.m.

sudo apt-get install python-pip build-essential python-dev python-setuptools python-numpy python-scipy python-matplotlib ipython git virtualenv python-pip -y
sudo pip install requests[security] pandas virtualenv jupyter
sudo apt-get install ipython-notebook python-pandas python-sympy python-nose -y
sudo pip install selenium sklearn nltk
sudo apt-get install silversearcher-ag -y
sudo add-apt-repository ppa:webupd8team/sublime-text-3
sudo apt-get update -y
sudo apt-get install sublime-text-installer
sudo pip install certifi backports.ssl-match-hostname scikit-learn
sudo pip install pyparsing python-dateutil pytz pyzmq six tornado jsonschema
sudo apt-get install libgstreamer-plugins-base0.10-dev r-base

sudo apt-get upgrade -y

python 3.4
$ sudo apt-get install build-essential checkinstall
$ sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev

$ cd /usr/src
$ wget https://www.python.org/ftp/python/3.4.3/Python-3.4.3.tgz
$ tar xzf Python-3.4.3.tgz

$ cd Python-3.4.3
$ sudo ./configure
$ sudo make altinstall

Datasets

Nov. 13, 2015, 12:42 p.m.

The UCI Machine Learning Repository is a great place to find sample datasets. Many of the datasets in scikit-learn are hosted here; however, there are more datasets available. Other notable sources include KDD, your local government agency, and Kaggle competitions.

Books to Read

Nov. 14, 2015, 1:57 p.m.

Understanding Physics -Isaac Asimov

Better Google Searches

Nov. 16, 2015, 3:03 a.m.

http://www.johntedesco.net/blog/2012/06/21/how-to-solve-impossible-problems-daniel-russells-awesome-google-search-techniques/

sklearn

Nov. 16, 2015, 6:54 p.m.

svm

random forests

NLP

Nov. 17, 2015, 9:49 a.m.

Sentiwordnet
wordnet

Stanford
sentiment tree bank

lexical analysis is slow
and not very accurate
varies by language and does note scale

pandas scales well

joblib parallel

human judges are not very accurate

facebook has millions of tagged words.
tagging system, built in, prompts user to use
provide input of details
crowd sourcing
emoticons

bag of words

Multinomial Naive Bayes

Hive, Presto and DataSwarm for data aquisition

Things to learn

Nov. 17, 2015, 10:05 a.m.

Pandas
Groupby
stack
unstack
.iat, at, query

REST APIs
FB, Twitter, Google and other social media networks,

semantic search,
NLP algos, pandas, data analysis.

Urllib, Selenium, Mechanize, Beautiful soup, regex, mongodb

NLTK

Nov. 17, 2015, 10:48 a.m.

tokens=word_tokenize(raw.decode('utf8').lower())

text=nltk.Text(tokens)

Regex

Nov. 17, 2015, 10:50 a.m.

finds most instances of bedrooms
text.findall('<\d>? (?:<bedrooms>|<bdrm>) <->? (?:<above>|<below>)? <grade>? <\d>?')

Finds a pattern repeating 4 times with no space
re.findall('(?P<x>\w+)(?P=x)(?P=x)(?P=x)','TitleTitleTitleTitle')

re.match('(?P<phone>\d{3}-\d{3}-\d{4})=(?P=phone)','333-444-4444=333-444-4444')

email=[A-z0-9._%-]+@[A-z0-9.-]+\.(?:[A-z]+|com|org|net|biz|info|name|aero|biz|info|jobs|museum|name)

integers,floats, and fractions and money =[.0-9$]+[$0-9.,/%]+

date dd-mm-yr

(?:0[1-9]|[12][0-9]|3[01])[- /.](?:0[1-9]|1[012])[- /.](?:19|20)\d\d

python functions

Nov. 17, 2015, 10:50 a.m.

def coprime(a,b):
minimum = min(a,b)
return [x==1 for x in xrange(minimum,0,-1) if a%x==0 and b%x==0][0]

def addTwoDigits(year):
return sum([int(x) for x in list(str(year))])

def arithmeticExpression(A, B, C):
var=['+', '-', '*','/']
return C in [eval(str(A)+str(x)+str(B)) for x in var]

def minesweeper(matrix):
lst=[]
lst2=[]
for row in matrix:
for ix in row:
if ix == True:
lst.append(1)
else:
lst.append(2)

lst2.append(lst)
lst=[]
return lst2

Histogram dictionary
from collections import defaultdict
words=defaultdict(int)

sentence = "Peter Piper picked a peck of pickled peppers A peck of pickled \
peppers Peter Piper picked If Peter Piper picked a peck of pickled \
peppers Wheres the peck of pickled peppers Peter Piper picked"

for word in sentence.split():
words[word]+=1

sorted(words.items(),key=lambda x: x[1],reverse=True)`

Goals

Nov. 17, 2015, 10:54 a.m.

prompts user for goals

creats path to get goals accomplished

step by step

monitors goal progress

prompts user to to tasks at certain times

rates user progress in the moments

does searches for what others are doing in this field and does comparisons.

Machine LEarning

Nov. 17, 2015, 10:58 a.m.

Classification

discrete values 0 or 1

Supervised Learning

we know what our correct output should look like, having the idea that there is some relationship between the input and output.

regression | classification

regression - predict results within continuous output. map input to continuous function

classification discrete output, map input to discrete categories.

Unsupervised

little or no idea what out results should look like. We can derive stucture where we don't necessarily know the effect of the variables.

clustering the data based on relationships among the variables in the data.

associative

Linear

look at data before you process
csr for sparse matrices
LIL

scikit image

Useful Websites

Nov. 19, 2015, 2:21 a.m.

https://anaconda.org/gallery

py2neo

Nov. 29, 2015, 3:26 p.m.

from py2neo import neo4j, node, rel
from py2neo import Graph, Path
from py2neo import Node, Relationship
graph = Graph("http://neo4j:12qw!@QW@localhost:7474/db/data/")
for indx,item in enumerate(list_of_dir):
if item[-8:]=='prep.txt':
filename=item.split('.')[0]

LOAD CSV WITH HEADERS FROM "file:///home/user/pandas.csv" AS line
FIELDTERMINATOR ','
WITH line
RETURN line.a

nodes=graph_db.create({'name':'mike',{name:'mike'}},)

rels=graph_db.create(('a','KNOWS','b'))

# Create a "People" index if one doesn't already exist
people = graph_db.get_or_create_index(neo4j.Node, "People"):

# Create two people nodes if they don't already exist
kiran = people.get_or_create("name", "Kiran", {"name": "Kiran"})
teja = people.get_or_create("name", "Teja", {"name": "Teja"})

# Relate the two
brothers, = graph_db.create((kiran, "BROTHER", teja))

print kiran
print teja
print brothers
from py2neo import neo4j
graph_db = neo4j.Graph("http://localhost:7474/db/data/")

# Create a "People" index if one doesn't already exist
people = graph_db.get_or_create_index(neo4j.Node, "People")

# Create two people nodes if they don't already exist
kiran = people.get_or_create("name", "Kiran", {"name": "Kiran"})
teja = people.get_or_create("name", "Teja", {"name": "Teja"})

# Relate the two
brothers, = graph_db.create((kiran, "BROTHER", teja))

print kiran
print teja
print brothers
from py2neo import neo4j, node, rel

graph = neo4j.Graph("http://localhost:7474/db/data/")

graph.create(
node('Person',name="Alice",), #0
node(name="Bob"), #1
node(name="Carol Smith"), #2
node(name="Dev"), #3
rel(0, "KNOWS", 1),
rel(3, "KNOWS", 2),
rel(0, "KNOWS", 2)
)

graph.create(
node('Filename',name=filename),
node('Rows',name='Rows'),
node('Columns',name='Columns'),
node('A',name='A'),
node('B',name='B'),
node('C',name='C'),
node('D',name='D'),
node('E',name='E'),
node('NUMBER',name='5'),
rel(0, "HAS", 1),
rel(0, "HAS", 2),
rel(1, "HAS", 3),
rel(1, "HAS", 4),
rel(1, "HAS", 5),
rel(1, "HAS", 6),
rel(1, "HAS", 7)





)

>>> from py2neo import Node, Relationship
>>> alice = Node("Person", name="Alice")
>>> bob = Node("Person", name="Bob")
>>> alice_knows_bob = Relationship(alice, "KNOWS", bob)
>>> graph.create(alice_knows_bob)

m = graph.merge_one("Model", "mid", 'MID_SR')
m.properties.update({
'vendor':"XX",
'model':"XYZ",
'software':"OS",
'modelVersion':"",
'hardware':"",
'softwareVesion':"12.06"
})

graph.push(m)

from py2neo import Graph
graph = Graph()
alice = Node("Person", name="Alice", email="alice@example.com")
bob = Node("Person", name="Bob", email="bob@mail.net")
graph.create(alice, bob)
graph.merge_one("Person", "email", "carol@somewhere.org")

import py2neo
from py2neo import Graph, Node, Relationship, Rev
py2neo.authenticate("localhost:7474", "neo4j", "12qw!@QW")
graph = Graph("http://localhost:7474/db/data/")
test=graph.create(
{'name':'mike'})

sed

Dec. 5, 2015, 11:50 a.m.

remove lines
for i in *.*; do sed -i '1,65d' $i;do
for i in *.*; do sed -i '200,300d' $i;done

text

Dec. 7, 2015, 6:36 p.m.

Articles should pass Copyscape and other plagiarism checks

ubuntu jupyter

Dec. 21, 2015, 2:06 a.m.

sudo apt-get update
sudo apt-get install python-pip
sudo apt-get install python-dev
sudo pip install jupyter pexpect pickleshare simplegeneric markupsafe zmq jsonschema

git

Jan. 7, 2016, 1:12 a.m.

git init .
git add .
git commit -m ''
git checkout HEAD filename: Discards changes in the working directory.
git reset HEAD filename: Unstages file changes in the staging area.
git reset SHA: Can be used to reset to a previous commit in your commit history.

git branch: Lists all a Git project's branches.
git branch branch_name: Creates a new branch.
git checkout branch_name: Used to switch from one branch to another.
git merge branch_name: Used to join file changes from one branch to another.
git branch -d branch_name: Deletes the branch specified.

list comprehensions

Jan. 8, 2016, 1:45 a.m.

def count_words(s,n):
return sorted([(x,list(s.split()).count(x)) for x in set(list(s.split()))],key=lambda x:(-x[1],x[0]),)[:n]

refer to self as being built
seen = set()
def self_func(s):
seen.add(s)
return s
set(self_func(s) for s in var if s not in seen and tuple(reversed(s)) not in seen)

Mapping integers to their representation over a given base
base = 10
digits = set(range(base))
representation_dict = { a*base**2 + b*base**1 + c*base**0 : (a, b, c) for a in digits for b in digits for c in digits }

ubuntu_heroku_book_store_django

Jan. 9, 2016, 11:32 p.m.

virtualenv venv_prod
cd venv_prod/
source bin/activate
pip install django==1.8
django-admin startproject --template=https://github.com/heroku/heroku-django-template/archive/master.zip --name=Procfile bookstore
cd bookstore

gedit requirements.txt
django==1.8

django-admin startapp store
git init;git add -A;git commit -m "Initial commit"
heroku create
git push heroku master

pip install dj_database_url
python manage.py makemigrations
heroku run python manage.py createsuperuser
heroku run python manage.py migrate
add app to the settings
under intsalled apps

create a folder templates

create a folder static

create a function in views

add a url to urls.py

views
def index(request):
context={}
return render(request,'index.html',context)

sockets

Jan. 17, 2016, 11:02 a.m.

import socket

mysock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
mysock.connect(('www.py4inf.com', 80))
mysock.send('GET http://www.pythonlearn.com/code/intro-short.txt HTTP/1.0\n\n')

while True:
data = mysock.recv(512)
if ( len(data) < 1 ) :
break
print data;

mysock.close()

selenium

Feb. 2, 2016, 12:37 p.m.

from selenium import webdriver
from selenium.webdriver.common.keys import Keys
driver = webdriver.Firefox()
url=''
driver.get(url)
driver.find_element_by_link_text('post to classifieds').click()
driver.find_element_by_xpath('html/body/article/section/form/blockquote/label[6]/input').click()
driver.find_element_by_tag_name('body').send_keys(Keys.TAB * 30 + Keys.SPACE)
time.sleep(2)
driver.find_element_by_id('FromEMail').send_keys('')

R

Feb. 8, 2016, 1:16 p.m.


sapply(vec, f): input is a vector. output is a vector/matrix, where element i is f(vec[i]) [giving you a matrix if f has a multi-element output]
lapply(vec, f): same as sapply, but output is a list?
apply(matrix, 1/2, f): input is a matrix. output is a vector, where element i is f(row/col i of the matrix)
tapply(vector, grouping, f): output is a matrix/array, where an element in the matrix/array is the value of f at a grouping g of the vector, and g gets pushed to the row/col names
by(dataframe, grouping, f): let g be a grouping. apply f to each column of the group/dataframe. pretty print the grouping and the value of f at each column.
aggregate(matrix, grouping, f): similar to by, but instead of pretty printing the output, aggregate sticks everything into a dataframe.]

jquery

Feb. 15, 2016, 12:29 a.m.

simple form validation
https://jsfiddle.net/mafamag0/3/

haskell

March 12, 2016, 1:18 p.m.

palindrome
let var=[x*y|x<-[100..999],y<-[100..999]]
maximum [x|x<-var,show x == (reverse $ show x)]

ghc --make name.hs

books
real world haskell
learn you a haskell for a great good
programming in haskell grahm

convert an int to list
[(x:[])::Int|x<-show 145]

jupyter instance
https://hub.docker.com/r/gregweber/ihaskell/

:set +s
time tracking

digit factorials
145,40585
let f n = sum [factorial (read (x:[])::Integer)|x<-show n]==n
[x|x<-[1..150],f n==n]

bash

March 12, 2016, 1:18 p.m.

renaming files
for file in ls *%*; do mv $file `echo $file|cut -d '%' -f1`.txt;done

Classes

April 25, 2016, 10:25 p.m.

class Customer(models.Model):
name = models.CharField(max_length=100)
email = models.EmailField(max_length=100)
address = models.CharField(max_length=100)
purchase_history = models.ForeignKey('cart.Invoice')

class Staff(models.Model):
name = models.CharField(max_length=100)
email = models.EmailField(max_length=100)
address = models.CharField(max_length=100)
bio = models.TextField()
position = models.CharField(max_length=20)

As you can see these two models are legitimate models with fields, but they do have common elements. In a lot of cases it is fine to leave them this way. However, if we use these same fields yet again it would be a good idea to use an abstract base class.

class ConactInfo(models.Model):
name = models.CharField(max_length=100)
email = models.EmailField(max_length=100)
address = models.CharField(max_length=100)

class Meta:
abstract = True

class Customer(ContactInfo):
purchase_history = models.ForeignKey('cart.Invoice')

class Staff(ContactInfo):
bio = models.TextField()
position = models.CharField(max_length=20)


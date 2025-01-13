svelte is a compilier
sveltekit is the framework to build website. meta-framework
is a reactive framework: updates components without refresh 
accessibility and progressive enhancement can just be toggled by saying it's true

folder-based routing
no get and post route 
a route has a server and component view

vite is a package management system 

if you want to host on Vercel you'll need to change the adapter-auto in the file svelte config

run dev shows you a normal version of your site

run build shows a complied version of your site 

the static folder is the public folder


the static folder also has the global CSS

git lense plugin

route has pages
lib has components


11-9-24

PE 

js
client side rendering 
client side refresh

CSS
@supports
smooth scrolling
feature detection 

use onMount

svelte animation
tween
motion 
fade

13-9-24
docent Vasilis
vasilis.nl
he has been educating for more than a decade
make weird website 
he likes to experiment and implement new features of CSS
he cares a lot about toegankelijkheid



13-9-24
code review 
our way of planning is good, we can implement planning poker
for the pull request add a before and after of the project with an image and code. 
make a template for the pull request

16-9-24

episch working method 

you can break it down in stories 
and assign the stories to the developers

you can break a story down into user stories. to make the task more specific and create all the work that has to be done.
make sure to ask yourself, the client, and a third party, every type of question on how an interface should work. 
from, how to store data, what can the user do or not do, all the logical relations between buttons, pages, and components

do research on writing good user stories 

task - write an epic (working method) with your team

planning poker : learn about it 

18-9-24
project choose 3:
deliotte
redpers
drop & heal


30-9-24
explanation on the structure of a svelte project

in src file heb je all the files that svelte need to load the page

inlog system happens in the 'server file'

.env file is where you store all your sensitive information
.env.example is where you store the information of what you need to start the project

vite is a build tool , just like bun or yarn 

routing in svelte
there are dynamic and static routes 

you can also make an error page <.erroe.svelte>
it pops up automatically when a route fails or when any type of error happens that doesn't disturb the svelte function self 

loading data in svelte 

binding

you bind data to elements
binding is reactivity for elements

library 
components go into the <lib> library

2-10-24

design critic

the design should be 
- understandable
- thorough down to the detail
- as little design as possible


the issues that we are gonna give and get can be documented in the project board and are useful for portflow comuniseren 

7-10-24

"software development is difficult"

kos nan ku ta pertenense na software development 
don't make me think
rubber ducking = talking out the problem
scrum

specification-based paradigm 
an iterative method for coding

agile woodenschat

minimal viable product 
optimal viable product

velocity = how many proper points you have burned during a sprint 

continues integration 

opdracht : 


![Image](https://github.com/user-attachments/assets/cce86b3b-ba8a-47cc-b3d8-bb2bd401b69e)


13-01-25 clean code

if you have the time to adjust or clean a code then do so 

- don't use abstract names for variables, functions, or other properties. names should reflect their function or purpose
- write small functions that come together to have a complex function
- write good and clear comments for your code 
- 

- verbeter slechte namen 
- opsplitsen vann grote functions
- delete redundant code 















**Naming Conventions:**<br />
**Variable Naming: **<br />
For variable naming lowercase camelCase should be used. <br />
**Example: **<br />
var movieName;<br />
var movieGenre;<br />

**Constant Naming:**<br />
Constants must be in uppercase. For multiple words constant names, underscores can be used between words. <br />
**Example:** <br />
const NAVIGATION_BAR = document.querySelectorAll(‘[data-nav-list]’);<br />
const ADD_MOVIE_BUTTON = document.queryselector(‘.movie-list_add-movie’);<br />

**Function Naming:**<br />
Functions should also be in lowercase camelCase. Functions which will return Boolean values should start with ‘is’ prefix.<br />
**Example:**<br />
function addMovie( ){<br />
…<br />
}<br />
function isUser( ){<br />
…<br />
}<br />



**Class Naming:**<br />
The name of the class should be in PascalCase.<br />
**Example:**<br />
class AddMovie{<br />
…<br />
}<br />

**Comment Conventions:**<br />
Comments should be used for a code which is difficult to understand. Comment should be written in prior line of the code they refer and should always be preceded by a blank line. Capitalize the first letter of the comment, and include a period at the end.<br />
**Example: **<br />
const addMovie(){<br />

//Create a new item.<br />
const newMovieItem = document.createElement(‘div’);<br />
newMovieItem.ClassName = ‘movie-list_movie-item’;<br />
…

**Code Indentation:**<br />
Two spaces should be used per indentation level.<br />
Example:<br />
if (movieName == isPresent){<br />
  addMovie();<br />
}<br />




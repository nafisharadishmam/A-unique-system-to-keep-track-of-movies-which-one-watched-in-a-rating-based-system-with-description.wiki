Coding Standards cover such areas as: <br />

**Naming standards:** This includes the naming of elements all the way down to the smallest variable. In covering larger-scale elements, this overlaps into what could be considered design standards.<br />
**File organization:** This includes file naming conventions and how the files will be organized on the file system. <br />
**Comment standards:** Too much emphasis on comments implies a lack of confidence that readable code is being written, plus there is always a concern that the comments are not up to date. Yet, a consistent approach to comments improves understandability and can support the ability to generate documentation from the code.<br />
**Coding conventions:** Consistent application of specific code-level conventions and the exclusion of some considered poor form improve the quality of the code.<br />
**White space:** Though it can be argued to be less critical than the other items listed here, a consistent usage of white space as indentation and blank lines also improves readability. <br />

In some cases, decisions will be arbitrary (like how much to indent). Each item in the standard should support one or more goals, improved communication being one of the most critical goals. Once the team agrees on a standard, all members of the teams are expected to follow it. With time, the team will use and modify the standard to develop a style that is well adapted to the environment. <br />

**CSS sample:**<br />
:root {<br />
    --red: rgb(229,9,20);<br />
    --white: rgb(255, 255, 255);<br />
    --black: rgb(0, 0, 0);<br />
}<br />

* {<br />
    margin: 0;<br />
    padding: 0;<br />
    font-family: 'Roboto', sans-serif;<br />
}<br />

/*Background image*/<br />
body {<br />
    position: absolute;<br />
    background: url('images/coding.jpg');<br />
    background-size: cover;<br />
    background-position: center center;<br />
    background-repeat: no-repeat;<br />
    background-attachment: fixed;<br />
    overflow-y: hidden;<br />
}<br />


**JS sample:**<br />

const navigationBar = document.querySelectorAll('[data-nav-list]');<br />
const addMovieButton = document.querySelector('.movie-list__add-movie');<br />
const movieModal = document.querySelector('.movie__modal-box');<br />
const closeMovieModal = document.querySelector('.close');<br />
//Adding movie into the list<br />
const addMovieToList = document.querySelector('#add-movie');<br />
const movieList = document.querySelector('.movie-system__movie-list');<br />
const selectGenre = document.querySelector('#movie-genre');<br />
const genreLogo = document.querySelector('.add-movie__genre-image');<br />
//Removing the empty message display<br />
const emptyMessage = document.querySelector('.movie-list__empty-item');<br />

//Add movie into the list<br />
const addMovie = () => {<br />
    //Create a new item<br />
    const newMovieItem = document.createElement('div');<br />
    newMovieItem.className = 'movie-list__movie-item';<br />

    //Place of movie description container<br />
    const newMovieDescriptionContainer = document.createElement('div');<br />
    newMovieDescriptionContainer.className = 'movie-description';<br />
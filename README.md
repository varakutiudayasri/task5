<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Notes App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <div class="container">

  <h1>Responsive Notes App</h1>

  <div class="top-section">
      <input type="text" id="noteInput" placeholder="Write a note...">
      <button id="addBtn">Add Note</button>
    </div>

  <input type="text" id="searchInput" placeholder="Search notes...">

  <div id="notesContainer"></div>

  </div>

  <script src="script.js"></script>
</body>
</html>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#f4f4f4;
  padding:20px;
}

.container{
  max-width:900px;
  margin:auto;
}

h1{
  text-align:center;
  margin-bottom:20px;
}

.top-section{
  display:flex;
  gap:10px;
  margin-bottom:15px;
}

.top-section input{
  flex:1;
  padding:12px;
  font-size:16px;
}

.top-section button{
  padding:12px 20px;
  border:none;
  background:#007bff;
  color:white;
  cursor:pointer;
  border-radius:5px;
}

#searchInput{
  width:100%;
  padding:12px;
  margin-bottom:20px;
  font-size:16px;
}

#notesContainer{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:15px;
}

.note{
  background:white;
  padding:15px;
  border-radius:10px;
  box-shadow:0 2px 8px rgba(0,0,0,0.1);
  word-wrap:break-word;
}

.note p{
  margin-bottom:15px;
}

.note button{
  padding:8px 12px;
  border:none;
  background:red;
  color:white;
  cursor:pointer;
  border-radius:5px;
}

@media(max-width:600px){

  .top-section{
    flex-direction:column;
  }

  .top-section button{
    width:100%;
  }
}
const noteInput = document.getElementById("noteInput");
const addBtn = document.getElementById("addBtn");
const notesContainer = document.getElementById("notesContainer");
const searchInput = document.getElementById("searchInput");

let notes = JSON.parse(localStorage.getItem("notes")) || [];

function saveNotes() {
  localStorage.setItem("notes", JSON.stringify(notes));
}

function displayNotes() {

  notesContainer.innerHTML = "";

  const searchText = searchInput.value.toLowerCase();

  notes.forEach((note, index) => {

  if(!note.toLowerCase().includes(searchText)){
      return;
    }

  const noteDiv = document.createElement("div");
    noteDiv.classList.add("note");

  noteDiv.innerHTML = `
  <p>${note}</p>
      <button onclick="deleteNote(${index})">
        Delete
      </button>
    `;

  notesContainer.appendChild(noteDiv);
  });
}

function addNote() {

  const noteText = noteInput.value.trim();

  if(noteText === ""){
    alert("Please write something");
    return;
  }

  notes.push(noteText);

  saveNotes();
  displayNotes();

  noteInput.value = "";
}

function deleteNote(index) {

  notes.splice(index,1);

  saveNotes();
  displayNotes();
}

addBtn.addEventListener("click", addNote);

searchInput.addEventListener("input", displayNotes);

displayNotes();

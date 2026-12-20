# next-topper-website
NEXT TOPPER – Educational Notes Selling Website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NEXT TOPPER | Study Smart</title>

<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}
body{background:#f4f7fc;color:#14264b}
header{background:#0b1d42;color:white;padding:18px 6%;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:23px;font-weight:bold}
.hero{background:linear-gradient(135deg,#0b1d42,#2056a0);color:white;text-align:center;padding:55px 15px}
.hero h1{font-size:34px;margin-bottom:12px}
.hero p{margin-bottom:20px}
button{cursor:pointer;border:0;border-radius:9px;padding:14px 20px;font-weight:bold}
.primary{background:#fff;color:#102957}
section{padding:35px 6%;text-align:center}
h2{margin-bottom:22px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:15px;max-width:750px;margin:auto}
.card{background:white;padding:25px 12px;border-radius:13px;box-shadow:0 3px 14px #00000012;border:1px solid #e5eaf2}
.card button{background:#eaf0ff;color:#12366e;width:100%;margin-top:14px}
.card h3{margin-bottom:8px}
.card p{color:#64748b;font-size:13px}
.hidden{display:none}
.back{background:#e4eaf5;color:#17345f;margin-bottom:20px}
.note{color:#64748b;font-size:13px;margin-top:15px}
footer{background:#0b1d42;color:white;text-align:center;padding:25px}
#selection{min-height:280px}
</style>
</head>

<body>

<header>
  <div class="logo">NEXT TOPPER</div>
  <div>📚 Study Smart</div>
</header>

<div class="hero">
  <h1>Study Smart. Score Better.</h1>
  <p>बेहतर तैयारी, बेहतर परिणाम।</p>
  <button class="primary" onclick="showClasses()">Explore Notes</button>
</div>

<section id="selection">

  <div id="classPage">
    <h2>Choose Your Class</h2>
    <div class="cards">

      <div class="card">
        <h3>Class 10th</h3>
        <p>Complete Study Notes</p>
        <button onclick="chooseClass('10th')">Select Class</button>
      </div>

      <div class="card">
        <h3>Class 12th</h3>
        <p>Complete Study Notes</p>
        <button onclick="chooseClass('12th')">Select Class</button>
      </div>

    </div>
  </div>

  <div id="boardPage" class="hidden">
    <button class="back" onclick="goBack('class')">← Back</button>
    <h2 id="boardTitle">Choose Your Board</h2>

    <div class="cards">
      <div class="card">
        <h3>CBSE Board</h3>
        <p>CBSE Study Notes</p>
        <button onclick="chooseBoard('CBSE')">Select Board</button>
      </div>

      <div class="card">
        <h3>UP Board</h3>
        <p>UP Board Study Notes</p>
        <button onclick="chooseBoard('UP Board')">Select Board</button>
      </div>
    </div>
  </div>

  <div id="categoryPage" class="hidden">
    <button class="back" onclick="goBack('board')">← Back</button>
    <h2 id="categoryTitle">Choose Notes Category</h2>

    <div class="cards">
      <div class="card">
        <h3>All Subjects Notes</h3>
        <p>Complete Subjects Bundle</p>
        <button onclick="chooseCategory('All Subjects')">Explore Bundle</button>
      </div>

      <div class="card">
        <h3>Per Subject Notes</h3>
        <p>Select Individual Subject</p>
        <button onclick="chooseCategory('Per Subject')">Explore Subjects</button>
      </div>
    </div>

    <p class="note">केवल उपलब्ध Notes ही आगे दिखाए जाएँगे।</p>
  </div>

  <div id="resultPage" class="hidden">
    <button class="back" onclick="goBack('category')">← Back</button>
    <h2 id="resultTitle">Your Selection</h2>

    <div class="card">
      <h3 id="resultDetails"></h3>
      <p>Notes Store अगले Development Step में जोड़ा जाएगा।</p>
    </div>
  </div>

</section>

<footer>
  <h3>NEXT TOPPER</h3>
  <p>Study Smart. Score Better.</p>
  <p>About Us | Contact Us | Privacy Policy</p>
  <p>© 2026 NEXT TOPPER</p>
</footer>

<!-- NOTES STORE -->

<div id="notesStore" style="display:none;padding:35px 6%;text-align:center;background:#f4f7fc;color:#14264b;">

  <h2>📚 NEXT TOPPER NOTES STORE</h2>
  <p id="storeInfo" style="margin:12px 0 25px;"></p>

  <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:15px;max-width:700px;margin:auto;">

    <div style="background:white;padding:22px;border-radius:12px;">
      <h3>All Subjects Bundle</h3>
      <h2>₹299</h2>
      <p>Complete Subject Notes</p>
      <button onclick="alert('Bundle product details will be added next!')" style="padding:12px;background:#12366e;color:white;border:0;border-radius:8px;margin-top:12px;">View Bundle</button>
    </div>

    <div style="background:white;padding:22px;border-radius:12px;">
      <h3>Individual Subject</h3>
      <h2>₹90</h2>
      <p>Choose Your Subject</p>
      <button onclick="showSubjects()" style="padding:12px;background:#12366e;color:white;border:0;border-radius:8px;margin-top:12px;">View Subjects</button>
    </div>

  </div>

  <div id="subjectList" style="display:none;margin:25px auto;max-width:700px;">
    <h3>Available Subjects</h3>
    <p style="margin:12px;">Subject list will be updated according to available notes.</p>
  </div>

  <button onclick="backToCategories()" style="padding:12px 20px;background:#e4eaf5;border:0;border-radius:8px;margin-top:25px;">← Back</button>

</div>

<script>

let selectedClass = "";
let selectedBoard = "";

function hidePages(){
  document.getElementById("classPage").classList.add("hidden");
  document.getElementById("boardPage").classList.add("hidden");
  document.getElementById("categoryPage").classList.add("hidden");
  document.getElementById("resultPage").classList.add("hidden");
}

function showClasses(){
  document.getElementById("notesStore").style.display="none";
  hidePages();
  document.getElementById("classPage").classList.remove("hidden");
  document.getElementById("selection").scrollIntoView({behavior:"smooth"});
}

function chooseClass(value){
  selectedClass = value;
  hidePages();

  document.getElementById("boardTitle").textContent =
    "Choose Board – Class " + value;

  document.getElementById("boardPage").classList.remove("hidden");
}

function chooseBoard(value){
  selectedBoard = value;
  hidePages();

  document.getElementById("categoryTitle").textContent =
    selectedClass + " | " + selectedBoard;

  document.getElementById("categoryPage").classList.remove("hidden");
}

function chooseCategory(value){
  hidePages();

  document.getElementById("notesStore").style.display="block";

  document.getElementById("storeInfo").textContent =
    "Class " + selectedClass + " | " + selectedBoard + " | " + value;

  document.getElementById("subjectList").style.display="none";

  document.getElementById("notesStore").scrollIntoView({behavior:"smooth"});
}

function showSubjects(){

  const subjects = selectedClass === "10th"
    ? ["Science","Mathematics","Social Science","English","Hindi"]
    : ["Physics","Chemistry","Mathematics","English","Hindi"];

  const list = document.getElementById("subjectList");

  list.style.display="block";

  list.innerHTML = "<h3>Available Subjects</h3>";

  subjects.forEach(subject => {

    const language =
      subject === "Hindi" || subject === "English"
      ? subject
      : (selectedBoard === "CBSE" ? "English" : "Hindi");

    list.innerHTML += `
      <div style="background:white;padding:18px;margin:15px auto;border-radius:12px;max-width:320px;">
        <h3>${subject}</h3>
        <p>Language: ${language}</p>
        <h2>₹90</h2>
        <p class="note">Subject notes will be added in the next step.</p>
      </div>
    `;

  });

}

function goBack(page){

  hidePages();

  if(page === "class")
    document.getElementById("classPage").classList.remove("hidden");

  if(page === "board")
    document.getElementById("boardPage").classList.remove("hidden");

  if(page === "category")
    document.getElementById("categoryPage").classList.remove("hidden");

}

function backToCategories(){

  document.getElementById("notesStore").style.display="none";

  document.getElementById("categoryPage").classList.remove("hidden");

  document.getElementById("subjectList").style.display="none";

}

</script>

</body>
</html>


let entries = JSON.parse(
  localStorage.getItem("journalEntries")
) || [];

let editId = null;

function saveEntry() {
  const title = document.getElementById("title").value.trim();
  const mood = document.getElementById("mood").value;
  const content = document.getElementById("content").value.trim();

  if (!title || !content) {
    alert("Please enter a title and journal content.");
    return;
  }

  if (editId !== null) {
    const entry = entries.find(item => item.id === editId);

    entry.title = title;
    entry.mood = mood;
    entry.content = content;
    entry.updatedAt = new Date().toLocaleString();

    editId = null;
    document.getElementById("saveBtn").textContent = "Save Entry";
  } else {
    entries.unshift({
      id: Date.now(),
      title,
      mood,
      content,
      date: new Date().toLocaleString()
    });
  }

  localStorage.setItem("journalEntries", JSON.stringify(entries));

  document.getElementById("title").value = "";
  document.getElementById("content").value = "";
  document.getElementById("mood").value = "Happy";

  displayEntries();
}

function displayEntries() {
  const container = document.getElementById("entries");
  const search = document.getElementById("search").value.toLowerCase();

  container.innerHTML = "";

  const filtered = entries.filter(entry =>
    entry.title.toLowerCase().includes(search) ||
    entry.content.toLowerCase().includes(search)
  );

  if (filtered.length === 0) {
    container.innerHTML = "<p>No journal entries found.</p>";
    return;
  }

  filtered.forEach(entry => {
    const card = document.createElement("div");
    card.className = "entry";

    const heading = document.createElement("h3");
    heading.textContent = entry.title;

    const details = document.createElement("p");
    details.textContent = "Mood: " + entry.mood;

    const date = document.createElement("small");
    date.textContent = "Date: " + entry.date;

    const content = document.createElement("p");
    content.textContent = entry.content;

    const edit = document.createElement("button");
    edit.textContent = "Edit";
    edit.onclick = () => editEntry(entry.id);

    const remove = document.createElement("button");
    remove.textContent = "Delete";
    remove.className = "delete-btn";
    remove.onclick = () => deleteEntry(entry.id);

    card.append(heading, details, date, content, edit, remove);
    container.appendChild(card);
  });
}

function editEntry(id) {
  const entry = entries.find(item => item.id === id);

  document.getElementById("title").value = entry.title;
  document.getElementById("mood").value = entry.mood;
  document.getElementById("content").value = entry.content;

  editId = id;
  document.getElementById("saveBtn").textContent = "Update Entry";

  window.scrollTo({ top: 0, behavior: "smooth" });
}

function deleteEntry(id) {
  if (!confirm("Are you sure you want to delete this entry?")) {
    return;
  }

  entries = entries.filter(item => item.id !== id);

  localStorage.setItem("journalEntries", JSON.stringify(entries));

  displayEntries();
}

displayEntries();

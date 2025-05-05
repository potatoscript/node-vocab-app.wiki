## 🌸 Project Structure Overview

You'll build a React app that:

* Displays a list of words from MongoDB
* Lets you add new vocabulary words via a form

---

## 🛠 Step 1: Create React App

From the root directory (next to your `jap-vocab-app`):

```bash
npx create-react-app jap-vocab-client
cd jap-vocab-client
npm install axios
```

---

## 📁 Folder Structure (`jap-vocab-client/`)

```bash
├── public/
│   └── index.html 
├── src/
│	├── components/
│	│   ├── VocabList.js
│	│   └── AddVocabForm.js
│	├── App.js
│	└── index.js
├── package.json
```

---

## 📦 Step 2: Install Axios

```bash
npm install axios
```

---

## ✍️ Step 3: `AddVocabForm.js`

```jsx
// src/components/AddVocabForm.js
import React, { useState } from 'react';
import axios from 'axios';

export default function AddVocabForm({ onAdd }) {
  const [formData, setFormData] = useState({
    word: '',
    pronunciation: '',
    meaning: '',
    example: ''
  });

  const handleChange = e => {
    setFormData({...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = async e => {
    e.preventDefault();
    try {
      const res = await axios.post('http://localhost:5000/api/vocab', formData);
      onAdd(res.data);  // Add to list
      setFormData({ word: '', pronunciation: '', meaning: '', example: '' });
    } catch (err) {
      console.error(err);
      alert("Failed to add word.");
    }
  };

  return (
    <form onSubmit={handleSubmit} style={{ marginBottom: '20px' }}>
      <input name="word" value={formData.word} onChange={handleChange} placeholder="Word" required />
      <input name="pronunciation" value={formData.pronunciation} onChange={handleChange} placeholder="Pronunciation" required />
      <input name="meaning" value={formData.meaning} onChange={handleChange} placeholder="Meaning" required />
      <input name="example" value={formData.example} onChange={handleChange} placeholder="Example Sentence" />
      <button type="submit">Add</button>
    </form>
  );
}
```

---

## 📄 Step 4: `VocabList.js`

```jsx
// src/components/VocabList.js
import React from 'react';

export default function VocabList({ vocabs }) {
  return (
    <div>
      {vocabs.map(v => (
        <div key={v._id} style={{ borderBottom: '1px solid #ccc', marginBottom: '10px' }}>
          <h3>{v.word} ({v.pronunciation})</h3>
          <p><strong>Meaning:</strong> {v.meaning}</p>
          <p><strong>Example:</strong> {v.example}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## 🧠 Step 5: `App.js`

```jsx
// src/App.js
import React, { useEffect, useState } from 'react';
import axios from 'axios';
import VocabList from './components/VocabList';
import AddVocabForm from './components/AddVocabForm';

function App() {
  const [vocabs, setVocabs] = useState([]);

  const fetchVocabs = async () => {
    try {
      const res = await axios.get('http://localhost:5000/api/vocab');
      setVocabs(res.data);
    } catch (err) {
      console.error(err);
    }
  };

  const addVocabToList = vocab => {
    setVocabs([vocab, ...vocabs]);
  };

  useEffect(() => {
    fetchVocabs();
  }, []);

  return (
    <div style={{ padding: '20px' }}>
      <h1>📚 Japanese Vocabulary Tracker</h1>
      <AddVocabForm onAdd={addVocabToList} />
      <VocabList vocabs={vocabs} />
    </div>
  );
}

export default App;
```

---

## 🧠 Step 6: `index.js`

```jsx
// src/index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);

```

---

## 🧠 Step 7: `index.html`

```html
<!-- public/index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#000000" />
    <title>Jap Vocab Client</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
  </body>
</html>
```

---

## ▶️ Step 8: Start React App

```bash
npm start
```

React will open in your browser: [http://localhost:3000](http://localhost:3000)

---

🥔 If your `package.json` is **missing the required `"scripts"` section**, including the `"start"` script. 

and caused your `npm start` doesn’t work.

You need to fix it as below:

---

### ✅ ✅ Replace your `package.json` with this fixed version:

```json
{
  "name": "jap-vocab-client",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "axios": "^1.9.0",
    "react": "^19.1.0",
    "react-dom": "^19.1.0",
    "react-scripts": "5.0.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
```


### ✅ Solution: **Remove the circular dependency**

Replace this part of your `dependencies`:

```json
"jap-vocab-client": "file:"
```

with nothing — just delete that line entirely.


### 🔧 Then, run the following commands:

```bash
# Save and close the package.json file first
npm install         # Reinstalls everything including react-scripts
npm start           # Starts the React dev server
```

---











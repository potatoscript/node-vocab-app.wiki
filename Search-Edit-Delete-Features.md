### **Add Search, Edit, Delete Features:**

We will allow the user to edit a vocab word by clicking on it. When clicked, it will show a form with the current data pre-filled, and the user can edit and update it.

#### Steps:

* Create an `EditVocabForm` component.
* On clicking a vocab item, open the `EditVocabForm` and pre-fill it with the selected vocab data.
* On form submission, send a `PUT` request to the backend to update the vocab in the database.

#### `VocabList.js`

You’ll need to modify `VocabList` to handle click events and call the edit function.

```javascript
import React from 'react';

const VocabList = ({ vocabs, onEdit, onDelete }) => {
  return (
    <div>
      <h2>Vocab List</h2>
      <ul>
        {vocabs.map((vocab) => (
          <li key={vocab._id} style={{ marginBottom: '10px', cursor: 'pointer' }}>
            <div onClick={() => onEdit(vocab)}>
              <strong>{vocab.word}</strong>: {vocab.meaning}
            </div>
            <button
              onClick={(e) => {
                e.stopPropagation();  // Prevent triggering onEdit when clicking on delete
                onDelete(vocab._id);
              }}
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default VocabList;

```

#### `App.js` - Edit logic

Add logic to handle editing. When the user clicks on a vocab item, you’ll populate a form to update the vocab.

```javascript
import React, { useEffect, useState } from 'react';
import axios from 'axios';
import VocabList from './components/VocabList';
import AddVocabForm from './components/AddVocabForm';

function App() {
  const [vocabs, setVocabs] = useState([]);
  const [search, setSearch] = useState('');
  const [editingVocab, setEditingVocab] = useState(null);

  const fetchVocabs = async () => {
    try {
      const res = await axios.get('http://localhost:5000/api/vocab');
      setVocabs(res.data);
    } catch (err) {
      console.error(err);
    }
  };

  const addVocabToList = (vocab) => {
    setVocabs([vocab, ...vocabs]);
  };

  const handleSearchChange = (e) => {
    setSearch(e.target.value);
  };

  const handleEdit = (vocab) => {
    setEditingVocab(vocab);
  };

  const handleDelete = async (id) => {
    try {
      await axios.delete(`http://localhost:5000/api/vocab/${id}`);
      setVocabs(vocabs.filter((vocab) => vocab._id !== id));
    } catch (err) {
      console.error(err);
    }
  };

  const handleUpdateVocab = (updatedVocab) => {
    setVocabs(vocabs.map((vocab) => (vocab._id === updatedVocab._id ? updatedVocab : vocab)));
  };

  const filteredVocabs = vocabs.filter(
    (vocab) =>
      vocab.word.toLowerCase().includes(search.toLowerCase()) ||
      vocab.meaning.toLowerCase().includes(search.toLowerCase()) ||
      vocab.example.toLowerCase().includes(search.toLowerCase())
  );

  useEffect(() => {
    fetchVocabs();
  }, []);

  return (
    <div style={{ padding: '20px' }}>
      <h1>📚 Japanese Vocabulary Tracker</h1>
      <input
        type="text"
        placeholder="Search for vocab..."
        value={search}
        onChange={handleSearchChange}
        style={{ padding: '8px', width: '100%', marginBottom: '20px' }}
      />
      <AddVocabForm
        onAdd={addVocabToList}
        editingVocab={editingVocab}
        setEditingVocab={setEditingVocab}
        onUpdate={handleUpdateVocab}  // Add this line to pass the update function
      />
      <VocabList vocabs={filteredVocabs} onEdit={handleEdit} onDelete={handleDelete} />
    </div>
  );
}

export default App;

```

### 3. **Add Delete Feature:**

The `handleDelete` function is already included in the `App.js` component. It sends a `DELETE` request to the backend and removes the vocab from the state once it's deleted successfully.

---

### `AddVocabForm.js` - Handle Editing

Modify `AddVocabForm.js` to handle both **adding** and **editing**:

```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const AddVocabForm = ({ onAdd, editingVocab, setEditingVocab, onUpdate }) => {
  const [word, setWord] = useState('');
  const [meaning, setMeaning] = useState('');
  const [example, setExample] = useState('');

  useEffect(() => {
    if (editingVocab) {
      setWord(editingVocab.word);
      setMeaning(editingVocab.meaning);
      setExample(editingVocab.example);
    }
  }, [editingVocab]);

  const handleSubmit = async (e) => {
    e.preventDefault();

    const newVocab = { word, meaning, example };
    if (editingVocab) {
      // Update existing vocab
      try {
        const res = await axios.put(`http://localhost:5000/api/vocab/${editingVocab._id}`, newVocab);
        onUpdate(res.data);  // Update the state with the updated vocab
        setEditingVocab(null);  // Reset the editing state after updating
      } catch (err) {
        console.error(err);
      }
    } else {
      // Add new vocab
      try {
        const res = await axios.post('http://localhost:5000/api/vocab', newVocab);
        onAdd(res.data);
      } catch (err) {
        console.error(err);
      }
    }

    setWord('');
    setMeaning('');
    setExample('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Word"
        value={word}
        onChange={(e) => setWord(e.target.value)}
        required
      />
      <input
        type="text"
        placeholder="Meaning"
        value={meaning}
        onChange={(e) => setMeaning(e.target.value)}
        required
      />
      <input
        type="text"
        placeholder="Example"
        value={example}
        onChange={(e) => setExample(e.target.value)}
        required
      />
      <button type="submit">{editingVocab ? 'Update' : 'Add'} Vocab</button>
    </form>
  );
};

export default AddVocabForm;

```

---

### **Backend (Ensure Update and Delete Routes Are Working):**

Make sure your backend `vocabRoutes.js` is handling the `PUT` and `DELETE` requests correctly.

#### `vocabRoutes.js`:

```javascript
const express = require('express');
const router = express.Router();
const Vocab = require('../models/Vocab');

// Get all vocab items
router.get('/', async (req, res) => {
  try {
    const vocabs = await Vocab.find();
    res.json(vocabs);
  } catch (err) {
    res.status(400).send('Error fetching vocab');
  }
});

// Add a new vocab
router.post('/', async (req, res) => {
  const { word, meaning, example } = req.body;
  const vocab = new Vocab({ word, meaning, example });
  try {
    const newVocab = await vocab.save();
    res.json(newVocab);
  } catch (err) {
    res.status(400).send('Error saving vocab');
  }
});

// Update a vocab
router.put('/:id', async (req, res) => {
  try {
    const updatedVocab = await Vocab.findByIdAndUpdate(req.params.id, req.body, { new: true });
    res.json(updatedVocab);
  } catch (err) {
    res.status(400).send('Error updating vocab');
  }
});

// Delete a vocab
router.delete('/:id', async (req, res) => {
  try {
    await Vocab.findByIdAndDelete(req.params.id);
    res.status(200).send('Vocab deleted');
  } catch (err) {
    res.status(400).send('Error deleting vocab');
  }
});

module.exports = router;
```


---

### Conclusion:

Now your app will support:

* **Searching** for vocab words.
* **Editing** a vocab when you click on a list item.
* **Deleting** a vocab by clicking the delete button.










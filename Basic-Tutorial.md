## 🧰 Prerequisites

✅ Docker MongoDB running (you’ve done this using `mongo:4.4`)
✅ Node.js and npm installed
✅ A code editor (like VS Code)

---

## 📁 Step 1: Setup Project

### 🧱 Create your app folder

```bash
mkdir jap-vocab-app
cd jap-vocab-app
npm init -y
```

### 📦 Install dependencies

```bash
npm install express mongoose body-parser cors
```

---

## 📝 Step 2: Create Project Structure

```bash
jap-vocab-app/
├── server.js
├── models/
│   └── Vocab.js
├── routes/
│   └── vocabRoutes.js
```

---

## 🔌 Step 3: MongoDB Model (`models/Vocab.js`)

```js
const mongoose = require('mongoose');

const vocabSchema = new mongoose.Schema({
  word: String,
  pronunciation: String,
  meaning: String,
  example: String,
  date_added: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('Vocab', vocabSchema);
```

---

## 🔁 Step 4: Routes (`routes/vocabRoutes.js`)

```js
const express = require('express');
const router = express.Router();
const Vocab = require('../models/Vocab');

// Create a new vocab
router.post('/', async (req, res) => {
  try {
    const vocab = new Vocab(req.body);
    await vocab.save();
    res.status(201).send(vocab);
  } catch (err) {
    res.status(400).send(err);
  }
});

// Get all vocabs
router.get('/', async (req, res) => {
  const vocabs = await Vocab.find().sort({ date_added: -1 });
  res.json(vocabs);
});

module.exports = router;
```

---

## 🚀 Step 5: Main App File (`server.js`)

```js
const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const cors = require('cors');
const vocabRoutes = require('./routes/vocabRoutes');

const app = express();
app.use(cors());
app.use(bodyParser.json());

// MongoDB connection (change if needed)
mongoose.connect('mongodb://localhost:27017/jap_vocab', {
  useNewUrlParser: true,
  useUnifiedTopology: true
}).then(() => console.log('MongoDB connected'))
  .catch(err => console.error('MongoDB error:', err));

// Routes
app.use('/api/vocab', vocabRoutes);

// Start server
const PORT = 5000;
app.listen(PORT, () => console.log(`Server running on http://localhost:${PORT}`));
```

---

## 🔧 Step 6: Start the Server

```bash
node server.js
```

---

## ✅ API Testing

Use **Postman** or **curl** to test.

### 📥 POST new word

```http
POST http://localhost:5000/api/vocab
Content-Type: application/json

{
  "word": "挑む",
  "pronunciation": "いどむ",
  "meaning": "to challenge",
  "example": "彼は難問に挑んだ。"
}
```

### 📤 GET all words

```http
GET http://localhost:5000/api/vocab
```

---


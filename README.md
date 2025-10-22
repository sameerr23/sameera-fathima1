const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');
const { v4: uuidv4 } = require('uuid');

const app = express();
app.use(cors());
app.use(express.json());

// MongoDB Atlas connection
mongoose.connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB connection error:', err));

// Love message schema
const loveSchema = new mongoose.Schema({
  from: String,
  to: String,
  message: String,
  date: { type: Date, default: Date.now }
});
const LoveMessage = mongoose.model('LoveMessage', loveSchema);

// API to send a love message
app.post('/api/love', async (req, res) => {
  const { from, to, message } = req.body;
  if (!from || !to || !message) return res.status(400).json({ error: 'All fields are required' });

  const loveMsg = new LoveMessage({ from, to, message });
  await loveMsg.save();
  res.json(loveMsg);
});

// API to get all love messages
app.get('/api/love', async (req, res) => {
  const messages = await LoveMessage.find();
  res.json(messages);
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));

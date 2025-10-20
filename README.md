const TelegramBot = require('node-telegram-bot-api');
const axios = require('axios');

const TELEGRAM_TOKEN = 'TOKEN_TELEGRAM';
const GITHUB_TOKEN = 'TOKEN_GITHUB';
const bot = new TelegramBot(TELEGRAM_TOKEN, { polling: true });

bot.on('message', (msg) => {
  const chatId = msg.chat.id;
  const messageText = msg.text;

  if (messageText === '/start') {
    bot.sendMessage(chatId, 'Selamat datang! Ketik /github untuk melihat info repository.');
  } else if (messageText === '/github') {
    axios.get(`https:                                        
      headers: {
        Authorization: `//api.github.com/repos/USERNAME/REPO`, {
      headers: {
        Authorization: `token ${GITHUB_TOKEN}`
      }
    })
    .then((response) => {
      const repoData = response.data;
      bot.sendMessage(chatId, `Nama Repository: ${repoData.name}\nDeskripsi: ${repoData.description}`);
    })
    .catch((error) => {
      console.error(error);
      bot.sendMessage(chatId, 'Gagal mengambil data repository.');
    });
  }
});# special-giggle
Welcome to the bot-a-la-con wiki!
const Discord = require("discord.js");
const client = new Discord.Client();

client.on('ready', () => {
  console.log(`Logged in as ${client.user.tag}!`);
});

client.on('message', msg => {
  if (msg.content === 'ping') {
    msg.reply('Pong!');
  }
});

client.login('NDgyMTkyMTQ1Mjc3NTE3ODQ1.DmShOQ.Ju32P_z-pm3TUGJrbR9yIyD-2w8');
$ node bot.js
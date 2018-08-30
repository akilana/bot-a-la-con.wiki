liste commandes basiques:

client.on("message", (message) => {
  if (!message.content === `${prefix}` || message.author.bot) return ;

  if (message.content.startsWith(prefix + "ping")) {
    message.channel.send("pong!");
  } else
  if (message.content.startsWith(prefix + "foo")) {
    message.channel.send("bar!");
   } else
   if (message.content ===`${prefix}server`) {
    message.channel.send(`Serveur: ${message.guild.name}\n membres: ${message.guild.memberCount}\n date de création:${message.guild.createdAt} `);
} else
 if (message.content === `${prefix}user-info`) {
  message.channel.send(`Your username: ${message.author.username}\nYour ID: ${message.author.id}`);
 } else 
 if (message.content === `${prefix}avatar`) {
  if (!message.mentions.users.size);
    return  message.channel.send(`Your avatar: ${message.author.displayAvatarURL}`);
  
  }else
  if( swearWords.some(word => message.content.includes(word)) ) 
message.channel.send("Oh no you said a bad word!!!");

});




client.on('message', message => {
  if (!message.guild) return;

  if (message.content === `${prefix}join`) {
    // Only try to join the sender's voice channel if they are in one themselves
    if (message.member.voiceChannel) {
      message.member.voiceChannel.join()
        .then(connection => { // Connection is an instance of VoiceConnection
          message.reply('je tai rejoins avec succès!! :wink:');
        })
        .catch(console.log);
        
      }
}
});


client.on('message', message => {
 if (message.content === `rip`) {
  message.channel.send('https://previews.123rf.com/images/arleevector/arleevector1509/arleevector150900006/45009766-la-pierre-tombale-grise-avec-rip-et-de-l-herbe-texte-effrayant-et-doigts-de-la-tombe-montrant-le-.jpg');
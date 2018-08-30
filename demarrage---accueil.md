
client.on('message', message => {
  console.log(message.content);
});

client.on('ready', () => {
  console.log('Ready!');
});
 
// Set the prefix
let prefix = "!";


client.on('guildMemberAdd', member => {

  const welcomechannel = member.guild.channels.find('id', '482957510265798668') // ID de notre channel
  var embed = new Discord.RichEmbed()
  .setColor('#76D880')
  .setDescription(`:inbox_tray: <@${member.user.id}> Bvn a toi,jeune padawan !!:beers:`)
  return welcomechannel.send({embed})
  
  });
  
  client.on('guildMemberRemove', member => {

    const welcomechannel = member.guild.channels.find('id', '482957510265798668') // ID de notre channel
    var embed = new Discord.RichEmbed()
    .setColor('#76D880')
    .setDescription(`:outbox_tray: <@${member.user.id}>nous a quitté !! :broken_heart: `)
    return welcomechannel.send({embed})
    
    });
import discord
from discord.ext import commands
from forDiscordbot2 import daily
from forDiscordbot2 import funfact

# Variabel intents menyimpan hak istimewa bot
intents = discord.Intents.default()
# Mengaktifkan hak istimewa message-reading
intents.message_content = True
# Membuat bot di variabel klien dan mentransfernya hak istimewa
client = discord.Client(intents=intents)

bot = commands.Bot(command_prefix='$', intents=intents)


@bot.event
async def on_ready():
    print(f'We have logged in as {bot.user}')

@bot.command()
async def hello(ctx):
    await ctx.send(f'Hi! I am a bot {bot.user}!')



@client.event
async def on_message(message):
    if message.author == client.user:
        return
    elif message.content.startswith('$dailytask'):
        await message.channel.send(daily())
    elif message.content.startswith('$funfact'):
        await message.channel.send(funfact())
    


    else:
        await message.channel.send(message.content)

client.run("  !TOKENMU!  ")

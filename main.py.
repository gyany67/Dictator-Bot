
import os
import random
import time
import sqlite3
from datetime import timedelta
from typing import Optional

import discord
from discord.ext import commands
from discord import app_commands
from dotenv import load_dotenv

load_dotenv()

TOKEN = os.getenv("DISCORD_TOKEN")

if not TOKEN:
    raise RuntimeError("DISCORD_TOKEN is missing!")

# DATABASE
db = sqlite3.connect("dictator_bot.db")

db.execute("""
CREATE TABLE IF NOT EXISTS xp (
    guild_id INTEGER,
    user_id INTEGER,
    total_xp INTEGER DEFAULT 0,
    PRIMARY KEY (guild_id, user_id)
)
""")

db.execute("""
CREATE TABLE IF NOT EXISTS blacklist (
    user_id INTEGER PRIMARY KEY,
    reason TEXT
)
""")

db.commit()


def get_xp(guild_id, user_id):
    row = db.execute(
        "SELECT total_xp FROM xp WHERE guild_id=? AND user_id=?",
        (guild_id, user_id)
    ).fetchone()
    return row[0] if row else 0


def add_xp(guild_id, user_id, amount):
    db.execute("""
    INSERT INTO xp (guild_id, user_id, total_xp)
    VALUES (?, ?, ?)
    ON CONFLICT(guild_id, user_id)
    DO UPDATE SET total_xp = total_xp + ?
    """, (guild_id, user_id, amount, amount))
    db.commit()


def get_level(xp):
    level = 0
    while xp >= 100 * (level + 1) ** 2:
        level += 1
    return level


def is_blacklisted(user_id):
    return db.execute(
        "SELECT 1 FROM blacklist WHERE user_id=?",
        (user_id,)
    ).fetchone() is not None


# BOT SETUP
class DictatorTree(app_commands.CommandTree):

    async def interaction_check(self, interaction):
        if is_blacklisted(interaction.user.id):
            await interaction.response.send_message(
                "You are blacklisted from using Dictator Bot.",
                ephemeral=True
            )
            return False
        return True


intents = discord.Intents.default()
intents.guild_messages = True
intents.message_content = True

bot = commands.Bot(
    command_prefix=commands.when_mentioned,
    intents=intents,
    tree_cls=DictatorTree
)

xp_cooldowns = {}
synced = False


@bot.event
async def on_ready():
    global synced

    if not synced:
        await bot.tree.sync()
        synced = True

    print(f"Dictator Bot online as {bot.user}")
    print("Slash commands synchronized!")


# XP SYSTEM
@bot.event
async def on_message(message):

    if message.author.bot or message.guild is None:
        return

    key = (message.guild.id, message.author.id)
    current_time = time.monotonic()

    if current_time - xp_cooldowns.get(key, 0) < 60:
        return

    xp_cooldowns[key] = current_time

    old_level = get_level(
        get_xp(message.guild.id, message.author.id)
    )

    earned = random.randint(15, 25)

    add_xp(message.guild.id, message.author.id, earned)

    new_xp = get_xp(message.guild.id, message.author.id)
    new_level = get_level(new_xp)

    if new_level > old_level:
        await message.channel.send(
            f"🎉 Congratulations {message.author.mention}!\n"
            f"You reached Level **{new_level}**!"
        )


# RANK COMMAND
@bot.tree.command(name="rank", description="Check your XP and level")
async def rank(
    interaction: discord.Interaction,
    member: Optional[discord.Member] = None
):
    if interaction.guild is None:
        return await interaction.response.send_message(
            "Use this command inside a server.",
            ephemeral=True
        )

    member = member or interaction.user
    xp = get_xp(interaction.guild.id, member.id)
    level = get_level(xp)

    current_xp = xp - (100 * level ** 2)
    required_xp = 100 * ((level + 1) ** 2) - (100 * level ** 2)

    embed = discord.Embed(
        title=f"🏆 {member.display_name}'s Rank",
        color=discord.Color.gold()
    )

    embed.add_field(name="Level", value=str(level))
    embed.add_field(name="Total XP", value=f"{xp:,}")
    embed.add_field(
        name="Progress",
        value=f"{current_xp}/{required_xp} XP"
    )
    embed.set_thumbnail(url=member.display_avatar.url)

    await interaction.response.send_message(embed=embed)


# LEADERBOARD
@bot.tree.command(
    name="leaderboard",
    description="View the server XP leaderboard"
)
async def leaderboard(interaction: discord.Interaction):

    if interaction.guild is None:
        return await interaction.response.send_message(
            "Use this command inside a server.",
            ephemeral=True
        )

    rows = db.execute("""
        SELECT user_id, total_xp
        FROM xp
        WHERE guild_id=?
        ORDER BY total_xp DESC
        LIMIT 10
    """, (interaction.guild.id,)).fetchall()

    embed = discord.Embed(
        title="🏆 Dictator Bot Leaderboard",
        color=discord.Color.gold()
    )

    if not rows:
        embed.description = "Nobody has earned XP yet!"
    else:
        for position, (user_id, xp) in enumerate(rows, start=1):
            embed.add_field(
                name=f"#{position} — <@{user_id}>",
                value=f"Level {get_level(xp)} | {xp:,} XP",
                inline=False
            )

    await interaction.response.send_message(embed=embed)


# BLACKLIST
@bot.tree.command(name="blacklist", description="Blacklist a user")
@app_commands.checks.has_permissions(administrator=True)
async def blacklist(
    interaction: discord.Interaction,
    user: discord.User,
    reason: str = "No reason provided"
):
    db.execute("""
        INSERT OR REPLACE INTO blacklist (user_id, reason)
        VALUES (?, ?)
    """, (user.id, reason))
    db.commit()

    await interaction.response.send_message(
        f"🚫 {user.mention} has been blacklisted.\nReason: {reason}"
    )


@bot.tree.command(name="unblacklist", description="Remove a user from blacklist")
@app_commands.checks.has_permissions(administrator=True)
async def unblacklist(
    interaction: discord.Interaction,
    user: discord.User
):
    db.execute(
        "DELETE FROM blacklist WHERE user_id=?",
        (user.id,)
    )
    db.commit()

    await interaction.response.send_message(
        f"✅ {user.mention} has been unblacklisted."
    )


@bot.tree.command(name="blacklist_list", description="View blacklisted users")
@app_commands.checks.has_permissions(administrator=True)
async def blacklist_list(interaction: discord.Interaction):

    rows = db.execute(
        "SELECT user_id, reason FROM blacklist"
    ).fetchall()

    if not rows:
        return await interaction.response.send_message(
            "The blacklist is empty."
        )

    description = "\n".join(
        f"• <@{user_id}> — {reason}"
        for user_id, reason in rows[:20]
    )

    embed = discord.Embed(
        title="🚫 Blacklisted Users",
        description=description,
        color=discord.Color.red()
    )

    await interaction.response.send_message(embed=embed)


# BAN
@bot.tree.command(name="ban", description="Ban a server member")
@app_commands.checks.has_permissions(ban_members=True)
async def ban(
    interaction: discord.Interaction,
    member: discord.Member,
    reason: str = "No reason provided"
):
    await interaction.response.defer()

    try:
        await member.ban(reason=reason)
        await interaction.followup.send(
            f"🔨 {member} has been banned.\nReason: {reason}"
        )
    except discord.Forbidden:
        await interaction.followup.send(
            "I don't have permission to ban that member."
        )


# KICK
@bot.tree.command(name="kick", description="Kick a server member")
@app_commands.checks.has_permissions(kick_members=True)
async def kick(
    interaction: discord.Interaction,
    member: discord.Member,
    reason: str = "No reason provided"
):
    await interaction.response.defer()

    try:
        await member.kick(reason=reason)
        await interaction.followup.send(
            f"👢 {member} has been kicked.\nReason: {reason}"
        )
    except discord.Forbidden:
        await interaction.followup.send(
            "I don't have permission to kick that member."
        )


# TIMEOUT
@bot.tree.command(name="timeout", description="Timeout a server member")
@app_commands.checks.has_permissions(moderate_members=True)
async def timeout(
    interaction: discord.Interaction,
    member: discord.Member,
    minutes: app_commands.Range[int, 1, 40320],
    reason: str = "No reason provided"
):
    await interaction.response.defer()

    try:
        until = discord.utils.utcnow() + timedelta(minutes=minutes)

        await member.timeout(until, reason=reason)

        await interaction.followup.send(
            f"⏳ {member.mention} has been timed out for {minutes} minutes."
        )

    except discord.Forbidden:
        await interaction.followup.send(
            "I don't have permission to timeout that member."
        )


# PURGE
@bot.tree.command(name="purge", description="Delete recent messages")
@app_commands.checks.has_permissions(manage_messages=True)
async def purge(
    interaction: discord.Interaction,
    amount: app_commands.Range[int, 1, 100]
):
    if not isinstance(
        interaction.channel,
        (discord.TextChannel, discord.Thread)
    ):
        return await interaction.response.send_message(
            "Use this command in a text channel.",
            ephemeral=True
        )

    await interaction.response.defer(ephemeral=True)

    try:
        deleted = await interaction.channel.purge(limit=amount)

        await interaction.followup.send(
            f"🧹 Deleted {len(deleted)} messages.",
            ephemeral=True
        )

    except discord.Forbidden:
        await interaction.followup.send(
            "I don't have permission to manage messages.",
            ephemeral=True
        )


# HELP
@bot.tree.command(name="help", description="Show bot commands")
async def help_command(interaction: discord.Interaction):

    embed = discord.Embed(
        title="🤖 Dictator Bot Commands",
        color=discord.Color.blue()
    )

    embed.add_field(
        name="XP System",
        value="/rank\n/leaderboard",
        inline=False
    )

    embed.add_field(
        name="Moderation",
        value="/ban\n/kick\n/timeout\n/purge",
        inline=False
    )

    embed.add_field(
        name="Administration",
        value="/blacklist\n/unblacklist\n/blacklist_list",
        inline=False
    )

    await interaction.response.send_message(embed=embed)


# ERROR HANDLING
@bot.tree.error
async def on_app_command_error(
    interaction: discord.Interaction,
    error: app_commands.AppCommandError
):

    if isinstance(error, app_commands.MissingPermissions):
        message = "❌ You don't have permission to use this command."

    elif isinstance(error, app_commands.CommandInvokeError):
        message = "❌ Something went wrong while executing this command."
        print(f"Command error: {error.original}")

    else:
        message = "❌ An error occurred."

    if interaction.response.is_done():
        await interaction.followup.send(message, ephemeral=True)
    else:
        await interaction.response.send_message(
            message,
            ephemeral=True
        )


# START BOT
bot.run(TOKEN)

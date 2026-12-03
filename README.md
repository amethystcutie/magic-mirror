# 🔮 Magic Mirror 🪞

This is an experimental notes app designed for phones. It's like a chat with an imaginary friend or plushy.

<p align="center">
<img src="https://raw.githubusercontent.com/amethystcutie/magic-mirror/refs/heads/main/assets/Screenshot_20261203_171943.png" width="40%">
<img src="https://raw.githubusercontent.com/amethystcutie/magic-mirror/refs/heads/main/assets/Screenshot_20261203_172019.png" width="40%">
</p>

I got the idea for this app when I realised I never actually use anything that AI gives me. This is supposed to be like a notes/to-do/reminder app that feels like texting someone. The idea was that you can talk to your plushies as your notes app, because telling someone what you're thinking makes it easier to remember.

I originally tried to use Svelte and Capacitor, but I couldn't figure it out so I changed everything to Godot.

I'm probably going to stick to games for the remainder of Terra, rather than apps. I might update this in my spare time however.

Svelte+Capacitor version is in the [svelte-bad](https://github.com/amethystcutie/magic-mirror/tree/svelte-bad) branch of this repository. That version is not supported and will never be updated. It is not currently functional.

This Godot version has been tested natively on Linux and Android, and the Windows version was tested in Wine.

Test Instructions:
1. Download the executable and run it.
2. Tap on a chat (there's only one, so tap on it)
3. Type messages and press send to send them

Notes:
- ***This application does not support Mac OS. I do not have the means to test Mac OS software or archives. If you want to use it on Mac, clone the repo and build it. This is unsupported.***
- This branch of the repo (main branch) is for the Godot version, not the Svelte version.

Entering certain keywords makes the bot respond or do things.
Saving isn't implemented yet

Right now all that's implemented is: 
1. `ping`: responds with `pong!`
2. `time`: outputs the current time

This is somewhat inspired by classic discord bots.

The way this relates to the theme of "split" is that you divide your notes and tasks between different plushies or imaginary friends.

Potential future updates to this app will add the option to create custom chats and characters, create reminders and schedules, receive notifications from your imaginary friends, and of course have more commands. I also want to add more complex commands that feel like natural language, still without using AI to process, something like the Minecraft plugin Skript.

**All code and content in this project is human-made without generative AI.** 

This software is licensed under the MIT License. See `LICENSE.md` for details.

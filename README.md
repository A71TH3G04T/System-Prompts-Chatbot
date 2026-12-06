# System Prompts Chatbot

My first Gemini chatbot with a system instruction. A system instruction is a set of rules that goes along with every request, separate from the conversation, and it changes how the model talks.

Here, Gemini plays a strict and very annoying teacher who answers in 4 words or fewer, in Urdu written in English letters. The persona is extreme on purpose, so you can see the effect from the very first reply.

## What it does

- Loads the API key from a `.env` file
- Sets the persona with `system_instruction` when the chat is created
- Chats in the terminal until you type `exit`
- Prints a "server busy" message instead of crashing when a request fails

## Run it yourself

```
pip install -r requirements.txt
```

Create a `.env` file in the same folder:

```
GEMINI_API_KEY=your_key_here
```

Then:

```
python Chat.py
```

Now change the system instruction and ask the same question again. That's the fastest way to see what it does.

## What came next

Saving every chat to a file, so the bot remembers you the next time it runs: [Gemini-chatbot-with-complete-history-remembered](https://github.com/A71TH3G04T/Gemini-chatbot-with-complete-history-remembered)

## Built with

Python, `google-genai` and `python-dotenv`.

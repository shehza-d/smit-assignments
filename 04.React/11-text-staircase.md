# 11. Text Staircase

**Difficulty:** Intermediate  
**Estimated time:** 20–25 minutes

![assignment preview](./imgs/11-text-staircase.png)

## Goal

Turn a message into a staircase of text that you can copy into a chat. Each line adds one more visible character until the last line shows the full message.

## Example

Type `Go big!` to get this result.

```text
G
Go
Go b
Go bi
Go big
Go big!
```

## What to build

- Add a text input and update the result as the user types.
- Keep spaces between words, but skip lines that would only add a space. Keep punctuation on its own step.
- Add a **Copy result** button that copies the entire staircase with its line breaks. Show **Copied!** after a successful copy.
- Clear the result and disable the button when the input is empty or contains only spaces.

## Optional challenge

Add an **Add emojis** checkbox, unchecked by default. When selected, append one emoji to each line. Include the emojis when copying, and remove them when the box is unchecked.

```text
G 🌱
Go 🌟
Go b 💪
Go bi ✨
Go big 🚀
Go big! 🎉
```

## Check your work

Try `You got this!` and paste the result into a chat draft. You should see 11 lines, starting with `Y` and ending with `You got this!`.

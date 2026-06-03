# info

Secure and customizable password generation tool.

## Run

1. Run `python password_generator.py` in your terminal.
2. Answer the prompts to choose the password length and character sets.
3. The script prints a generated password that includes the selected character types.

## Notes

- The generator uses `random.SystemRandom` for cryptographically stronger randomness.
- The password always includes at least one character from each selected character set.
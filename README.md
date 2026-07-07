# ScriptCards Highlighting for Notepad++

Syntax highlighting support for editing Roll20 ScriptCards files in Notepad++.

This package includes a Notepad++ User Defined Language file for ScriptCards and an EnhanceAnyLexer configuration for richer ScriptCards-specific highlighting.

## Requirements

- Notepad++
- EnhanceAnyLexer plugin for Notepad++

The XML file gives Notepad++ a ScriptCards language entry and associates `.scard` and `.scriptcard` files with it. EnhanceAnyLexer adds the regex-based highlighting needed for ScriptCards command tags, references, labels, buttons, and conditional operators.

## Files

```text
ScriptCards_Dark.xml
ScriptCards_Light.xml
EnhanceAnyLexerConfig-ScriptCards.ini
README.md
VERSION.txt
examples/test-scriptcards-highlighting.scard
examples/test-repeating-operators.scard
```

Use **one** XML file:

- `ScriptCards_Dark.xml` for dark Notepad++ themes.
- `ScriptCards_Light.xml` for light Notepad++ themes.

Do not install both XML files at the same time. Both define the same Notepad++ language name, `ScriptCards`, so installing both can cause duplicate language or file-association issues.

## Installation

### 1. Install the ScriptCards language file

In Notepad++, open:

```text
Language > User Defined Language > Open User Defined Language folder...
```

Copy **one** of these files into that folder:

```text
ScriptCards_Dark.xml
```

or

```text
ScriptCards_Light.xml
```

Close all Notepad++ windows and reopen Notepad++.

After restart, `.scard` and `.scriptcard` files should automatically use the `ScriptCards` language. You can also select it manually from:

```text
Language > ScriptCards
```

### 2. Install EnhanceAnyLexer

Install the EnhanceAnyLexer plugin for Notepad++.

After installing it, start Notepad++ once so the plugin creates its configuration file.

### 3. Add the ScriptCards EnhanceAnyLexer rules

Open your EnhanceAnyLexer configuration file, usually named:

```text
EnhanceAnyLexerConfig.ini
```

It is commonly located somewhere under the Notepad++ plugin configuration folder, such as:

```text
Notepad++\plugins\Config\EnhanceAnyLexer\EnhanceAnyLexerConfig.ini
```

Open `EnhanceAnyLexerConfig.ini` and paste in the contents of:

```text
EnhanceAnyLexerConfig-ScriptCards.ini
```

If your EnhanceAnyLexer config already has a `[ScriptCards]` section, replace the old `[ScriptCards]` section with the one from this package.

Save the file, then close all Notepad++ windows and reopen Notepad++.

## What should be highlighted

The full setup highlights common ScriptCards structures, including:

- comments beginning with `--/`;
- ScriptCards statement tags such as `--#title|`, `--&Variable|`, `--?`, `--:Label|`, `-->GOSUB|`, `--~Result|`, and `--%Loop|`;
- repeating-section commands such as `--Rfind|` and `--Rnext|`;
- conditional operators such as `-eq`, `-inc`, `-imatch`, `-and`, and `-or`;
- string, roll, array, object, Roll20 attribute, and Roll20 query references;
- ScriptCards button tags such as `[button]`, `[rbutton]`, and `[sheetbutton]`;
- common inline table and formatting tags such as `[t]`, `[tr]`, `[td]`, `[b]`, `[br]`, and `[hr]`.

Plain output text and CSS content after a ScriptCards `|` delimiter should remain the normal editor foreground color.

## Updating

To update from an older version:

1. Replace the old ScriptCards XML file in your Notepad++ User Defined Language folder.
2. Replace the old `[ScriptCards]` section in `EnhanceAnyLexerConfig.ini`.
3. Close all Notepad++ windows and reopen Notepad++.

## Testing

After installation, open:

```text
examples/test-scriptcards-highlighting.scard
```

and:

```text
examples/test-repeating-operators.scard
```

These files include comments, variables, conditions, GOSUB/GOTO labels, repeating-section commands, buttons, and inline table tags.

## Notes

Notepad++ User Defined Languages are not full language parsers. ScriptCards has flexible syntax with nested Roll20 references, inline tags, buttons, CSS, and generated text. The XML file is intentionally conservative so it does not cause large sections of a script to be incorrectly colored. EnhanceAnyLexer supplies the regex-based highlighting that the base UDL system cannot provide.

# ScriptCards Highlighting for Notepad++

Syntax highlighting support for editing Roll20 ScriptCards files in Notepad++.

This package requires both parts included here:

1. A Notepad++ User Defined Language XML file for the `ScriptCards` language.
2. ScriptCards rules for the EnhanceAnyLexer plugin.

The XML file gives Notepad++ the `ScriptCards` language entry and associates `.scard` and `.scriptcard` files with it. EnhanceAnyLexer applies the ScriptCards-specific regex highlighting for command tags, references, labels, buttons, conditionals, and other ScriptCards syntax.

## Requirements

- Notepad++
- EnhanceAnyLexer plugin for Notepad++

EnhanceAnyLexer is required. The XML file by itself only provides basic language registration and fallback highlighting.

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

Follow all three steps. This is one installation process; the XML file and EnhanceAnyLexer rules are both required for the highlighting to work as intended.

### Step 1: Install EnhanceAnyLexer

Install the EnhanceAnyLexer plugin for Notepad++.

After installing the plugin, start Notepad++ once so EnhanceAnyLexer can create its configuration file.

### Step 2: Install the ScriptCards XML language file

In Notepad++, open:

```text
Language > User Defined Language > Open User Defined Language folder...
```

Copy **one** of these files into that folder:

```text
ScriptCards_Dark.xml
```

or:

```text
ScriptCards_Light.xml
```

Use the dark file for dark Notepad++ themes and the light file for light Notepad++ themes.

### Step 3: Add the ScriptCards EnhanceAnyLexer rules

Open the EnhanceAnyLexer configuration file:

```text
EnhanceAnyLexerConfig.ini
```

It is usually located under the Notepad++ plugin configuration folder, commonly at:

```text
Notepad++\plugins\Config\EnhanceAnyLexer\EnhanceAnyLexerConfig.ini
```

Open the included file:

```text
EnhanceAnyLexerConfig-ScriptCards.ini
```

Copy the full `[ScriptCards]` section from that file and paste it into `EnhanceAnyLexerConfig.ini`.

If `EnhanceAnyLexerConfig.ini` already contains a `[ScriptCards]` section from an older version, replace the old `[ScriptCards]` section with the one from this package.

Save `EnhanceAnyLexerConfig.ini`, close all Notepad++ windows, and reopen Notepad++.

## Using the language

After installation, `.scard` and `.scriptcard` files should automatically use the `ScriptCards` language.

You can also select it manually from:

```text
Language > ScriptCards
```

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

## Updating

To update from an older version:

1. Replace the old ScriptCards XML file in your Notepad++ User Defined Language folder with either `ScriptCards_Dark.xml` or `ScriptCards_Light.xml` from the new package.
2. Replace the old `[ScriptCards]` section in `EnhanceAnyLexerConfig.ini` with the new `[ScriptCards]` section from `EnhanceAnyLexerConfig-ScriptCards.ini`.
3. Close all Notepad++ windows and reopen Notepad++.

## Notes

Notepad++ User Defined Languages are not full language parsers. ScriptCards has flexible syntax with nested Roll20 references, inline tags, buttons, CSS, and generated text. The XML file is intentionally conservative so it does not cause large sections of a script to be incorrectly colored. EnhanceAnyLexer supplies the regex-based highlighting that the base UDL system cannot provide.

The [manual](https://paladin-t.github.io/b8/docs/manual) is the overall technical reference of BASIC8. But it might be hard to read over screens of text. This page is the manual of the manual, explains what are in parts. Could help to find out where to start with from a specific aspect.

## Table of content from the manual

* Part I. Fundamental _Overview of BASIC8, explains what it is and what it's not._
	* [Getting started](https://paladin-t.github.io/b8/docs/manual#getting-started)
		* [Operations](https://paladin-t.github.io/b8/docs/manual#operations) _Some generic shortcut keys._
		* [Specifications](https://paladin-t.github.io/b8/docs/manual#specifications) _Technical specifications of the fictional computer._
		* [Disk library](https://paladin-t.github.io/b8/docs/manual#disk-library)
		* [Configuration](https://paladin-t.github.io/b8/docs/manual#configuration)
		* [Sharing](https://paladin-t.github.io/b8/docs/manual#sharing)
			* [Exporter and importer](https://paladin-t.github.io/b8/docs/manual#exporter-and-importer)
			* [Disks](https://paladin-t.github.io/b8/docs/manual#disks)
			* [Recording GIF](https://paladin-t.github.io/b8/docs/manual#recording-gif)
* Part II. Syntax _About how the language is, recommended to read through quickly while first using. Do not need to remember all of them, you'll be familiar with it after using it for a while._
	* [Basic principles](https://paladin-t.github.io/b8/docs/manual#basic-principles)
		* [Variable and data types](https://paladin-t.github.io/b8/docs/manual#variable-and-data-types) _Read this before writing code._
			* [Number](https://paladin-t.github.io/b8/docs/manual#number)
			* [String](https://paladin-t.github.io/b8/docs/manual#string)
		* [Comment](https://paladin-t.github.io/b8/docs/manual#comment) _Supports single-line comment by `REM` and `'`, and multi-line comment by `'[`/`']`._
		* [Arithmetic and relational operations](https://paladin-t.github.io/b8/docs/manual#arithmetic-and-relational-operations) _With intuitive maths notations and words._
		* [Bitwise operations](https://paladin-t.github.io/b8/docs/manual#bitwise-operations)
		* [String operations](https://paladin-t.github.io/b8/docs/manual#string-operations) _Read this, "String functions" (in the "Basic function") and "Text" (in the "Libraries") for all string manipulations in BASIC8._
		* [Array](https://paladin-t.github.io/b8/docs/manual#array) _Supports either `real` or `string` as element type, consider using `list` or `dict` to collect complex data types._
	* [Control structures](https://paladin-t.github.io/b8/docs/manual#control-structures) _Won't take you long if you already know how to program, to learn the similarities and differences with other languages. Read this if you are new to programming, just ignore whatever you couldn't understand, and come back to it when you feel like you need it._
		* [Conditional](https://paladin-t.github.io/b8/docs/manual#conditional)
		* [Looping](https://paladin-t.github.io/b8/docs/manual#looping)
		* [Jumping](https://paladin-t.github.io/b8/docs/manual#jumping)
	* [Advanced syntax](https://paladin-t.github.io/b8/docs/manual#advanced-syntax)
		* [Collections](https://paladin-t.github.io/b8/docs/manual#collections) _Including `list` and `dict`, which can store most data types in BASIC8._
			* [Iterators](https://paladin-t.github.io/b8/docs/manual#iterators)
		* [Sub routine](https://paladin-t.github.io/b8/docs/manual#sub-routine) _A.k.a. "function", always helps to sort out parts in longer programs, although it's possible to write plain code._
			* [Variadic](https://paladin-t.github.io/b8/docs/manual#variadic)
		* [Lambda](https://paladin-t.github.io/b8/docs/manual#lambda) _Not required to make something. Ignore this if you are new to programming, and couldn't understand it well for the moment. But it's a common to see concept in modern programming._
		* [Class](https://paladin-t.github.io/b8/docs/manual#class) _Not required to make something. Ignore this if you are new to programming, and couldn't understand it well for the moment._
		* [Typing](https://paladin-t.github.io/b8/docs/manual#typing) _Variables don't have type, but values do in BASIC8._
		* [Importing another file](https://paladin-t.github.io/b8/docs/manual#importing-another-file) _Won't be difficult to understand, helps to separate your program into files._
		* [Coroutine](https://paladin-t.github.io/b8/docs/manual#coroutine) _Not required to make something. Ignore this if you are new to programming, and couldn't understand it well for the moment. But it's a powerful weapon._
		* [Automatic memory management](https://paladin-t.github.io/b8/docs/manual#automatic-memory-management) _Consider to set unused variables to `nil`, if it's holding referenced data types (eg. `sprite`, `map`, most data types in the "Libraries" section, etc)._
	* [Generic functions](https://paladin-t.github.io/b8/docs/manual#generic-functions) _Remember `PRINT` for debugging, click `Window`, `Output` to see its output._
* Part III. Game driver _How to make your program interactive and, how a user of your program interacts with it. The minimum knowledge to make something playable._
	* [Graphics](https://paladin-t.github.io/b8/docs/manual#graphics) _How to make something visible._
		* [Primitives](https://paladin-t.github.io/b8/docs/manual#primitives)
		* [Sprite](https://paladin-t.github.io/b8/docs/manual#sprite) _With multiple frames. Often used for characters, enemies, maybe some effects, etc._
		* [Map](https://paladin-t.github.io/b8/docs/manual#map) _With up to 4 layers. Often used for backgrounds, foregrounds, maybe lookup tables, etc._
		* [Quantized](https://paladin-t.github.io/b8/docs/manual#quantized) _Image with single frame, palette indexed. Often used for static backgrounds, etc. Can be imported from `bmp`, `png`, etc. in the editor_
	* [Input](https://paladin-t.github.io/b8/docs/manual#input) _How to acquire user input from devices._
		* [Mouse and touch](https://paladin-t.github.io/b8/docs/manual#mouse-and-touch)
		* [Gamepad](https://paladin-t.github.io/b8/docs/manual#gamepad)
		* [Keyboard](https://paladin-t.github.io/b8/docs/manual#keyboard)
	* [Audio](https://paladin-t.github.io/b8/docs/manual#audio) _How to make some sound._
		* [Music](https://paladin-t.github.io/b8/docs/manual#music)
		* [Sound effects](https://paladin-t.github.io/b8/docs/manual#sound-effects)
* Part IV. Functions _Utilities, do not need to remember them. Pick up proper ones if anything can't be solved with the language itself or game driver._
	* [Basic functions](https://paladin-t.github.io/b8/docs/manual#basic-functions)
		* [Math functions](https://paladin-t.github.io/b8/docs/manual#math-functions) _How to trim a `real` number to `int`, trigonometric functions, etc._
		* [String functions](https://paladin-t.github.io/b8/docs/manual#string-functions) _Basic BASIC string functions. See "Text" in the "Libraries" for advanced ones._
		* [Data transfer and persistence](https://paladin-t.github.io/b8/docs/manual#data-transfer-and-persistence) _`DATA`, `READ` and `RESTORE` are supported. Notice `PERSIST`, which is easy to save/load game progress within one or two lines of code._
	* [Libraries](https://paladin-t.github.io/b8/docs/manual#libraries) _Which makes BASIC8 more than only about gaming._
		* [Algorithm](https://paladin-t.github.io/b8/docs/manual#algorithm) _Built-in algorithms._
			* [Pathfinding](https://paladin-t.github.io/b8/docs/manual#pathfinding) _An `A-star` algorithm._
		* [Archive](https://paladin-t.github.io/b8/docs/manual#archive) _To zip/unzip._
		* [Bytes](https://paladin-t.github.io/b8/docs/manual#bytes) _Binary buffer._
		* [Database](https://paladin-t.github.io/b8/docs/manual#database) _SQL._
		* [Date time](https://paladin-t.github.io/b8/docs/manual#date-time)
		* [File](https://paladin-t.github.io/b8/docs/manual#file) _To read/write files._
		* [GUI](https://paladin-t.github.io/b8/docs/manual#gui) _To popup something._
		* [Image](https://paladin-t.github.io/b8/docs/manual#image) _Could be used to bring your own tools or something._
		* [IO](https://paladin-t.github.io/b8/docs/manual#io) _File information, directory information. Borrowed from DotNET._
		* [JSON](https://paladin-t.github.io/b8/docs/manual#json) _Who needs XML?_
		* [Math](https://paladin-t.github.io/b8/docs/manual#math) _Few more functions._
			* [Vector and matrix](https://paladin-t.github.io/b8/docs/manual#vector-and-matrix) _Value typed rather than referenced typed. You don't need to invent it again._
		* [Network](https://paladin-t.github.io/b8/docs/manual#network) _Either as server or client, via TCP or UDP._
		* [System](https://paladin-t.github.io/b8/docs/manual#system) _Some platform dependent._
		* [Text](https://paladin-t.github.io/b8/docs/manual#text) _More useful string functions._
		* [Web](https://paladin-t.github.io/b8/docs/manual#web) _Yes._
* Part V. Editors _How you interact with the built-in editors. Only read this once you need to, otherwise ignore it._
	* [Editors](https://paladin-t.github.io/b8/docs/manual#editors)
		* [Code](https://paladin-t.github.io/b8/docs/manual#code)
		* [Sprite asset](https://paladin-t.github.io/b8/docs/manual#sprite-asset)
		* [Map asset](https://paladin-t.github.io/b8/docs/manual#map-asset)
			* [Tiles asset](https://paladin-t.github.io/b8/docs/manual#tiles-asset)
		* [Quantized asset](https://paladin-t.github.io/b8/docs/manual#quantized-asset)
* Part VI. Appendix _We often ignore this part of a manual, but notice not to use the "Reserved words"._
	* [Built-in sound fonts](https://paladin-t.github.io/b8/docs/manual#built-in-sound-fonts)
	* [Reserved words](https://paladin-t.github.io/b8/docs/manual#reserved-words)
	* [Type names](https://paladin-t.github.io/b8/docs/manual#type-names)

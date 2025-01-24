<html><body>
<!--StartFragment--><html><head></head><body><h1><strong>ATS: Atomic Table Scripting Language</strong></h1>
<p>ATS is an esoteric programming language where instructions are written using element symbols from the periodic table. This unique language maps atomic symbols to operations, allowing for creative use of the periodic table in programming.</p>
<hr>
<h2><strong>How It Works</strong></h2>
<ol>
<li>
<p><strong>Program Structure</strong>:</p>
<ul>
<li>A program consists of a series of periodic table element symbols and optional numerical multipliers.</li>
<li>Elements correspond to commands or actions within the interpreter.</li>
</ul>
</li>
<li>
<p><strong>Execution Process</strong>:</p>
<ul>
<li>The program is parsed by the interpreter, translating element symbols into commands using their atomic numbers.</li>
<li>Execution modifies internal memory structures or performs input/output operations.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Key Features</strong></h2>
<ul>
<li>
<p><strong>Memory Model</strong>:</p>
<ul>
<li><strong>Integer Memory (<code>intMemory</code>)</strong>: Stores numeric values.</li>
<li><strong>Boolean Memory (<code>boolMemory</code>)</strong>: Stores true/false states.</li>
<li><strong>String Memory (<code>strMemory</code>)</strong>: Stores strings for output and manipulation.</li>
</ul>
</li>
<li>
<p><strong>Memory Pointer (<code>iterator</code>)</strong>:</p>
<ul>
<li>Points to the current position in memory.</li>
<li>Modified by commands to navigate and manipulate memory.</li>
</ul>
</li>
<li>
<p><strong>Command Syntax</strong>:</p>
<ul>
<li>Each command consists of an atomic symbol.</li>
<li>Optional multipliers before an element repeat the associated operation. For example: <code>2C</code> is the same as <code>C C</code> </li>
<li>Comments can be made using <code>#</code>, and stop at the next line break. For example: <code>He C He # this is a comment</li>
<li>All the white spaces are ignored. For example: <code>He C</code> is the same as <code>HeC</code> or as <code>H e C</code>
</ul>
</li>
</ul>
<hr>
<h2><strong>Supported Commands</strong></h2>

<p>As of version 0.0.2 the supported commands are the following:</p>

Command | Element | Description
-- | -- | --
H | Hydrogen | Appends the integer value at the pointer to the string memory as a character.
He | Helium | Sets the integer memory at the pointer to the enclosed value.
Li | Lithium | Moves the memory pointer one position to the right.
Be | Beryllium | Moves the memory pointer one position to the left.
C | Carbon | Outputs the string memory at the pointer.
O | Oxygen | Takes input and stores it in string memory.
Ne | Neon | Appends the integer enclosed value to the string memory as a character.
Na | Sodium | Sets the memory pointer to the enclosed value.
Mg | Magnesium | Resets the memory pointer to position 0.
K | Potassium | Increments the memory pointer by the enclosed value.
Ca | Calcium | Decrements the memory pointer by the enclosed value.


<hr>
<h2><strong>Example Program</strong></h2>
<h3><strong>"Hello, World!"</strong></h3>
<pre><code class="language-plaintext">Ne Hf Ne
Ne Md Ne 
Ne Hs Ne 
Ne Hs Ne 
Ne Rg Ne 
Ne Ru Ne 
Ne Ge Ne 
Ne Fr Ne 
Ne Rg Ne 
Ne Fl Ne 
Ne Hs Ne 
Ne Fm Ne 
Ne As Ne 
Ne F H Ne
C
</code></pre>
<h3><strong>Explanation</strong>:</h3>
<ol>
<li>Each <code>Ne [Element] Ne</code> appends the atomic number of the enclosed elements to the string memory as a character.

Note: In the second from last line, if <code>Ne Ne Ne</code> was written instead of <code>Ne F H Ne</code> it would cause an error, as the code would interpret it as if nothing is in between the first two <code>He</code>'s and the third one is never closed.</li>
<li><code>C</code> outputs the collected string, which is <code>"Hello, World!"</code>.</li>
</ol>
<hr>
<h2><strong>Error Handling</strong></h2>
<ul>
<li><strong>Invalid Element</strong>: If an unrecognized symbol is encountered, a syntax error is thrown.</li>
<li><strong>Unused Element</strong>: If an unused element is read by the interpreter, the program terminates with an error message.</li>
</ul>
<hr>
<h2><strong>Usage</strong></h2>
<ol>
<li>
<p><strong>File Execution</strong>:</p>
<ul>
<li>Save your program in a file with the <code>.ats</code> extension.</li>
<li>Run the interpreter to execute the program.</li>
</ul>
</li>
<li>
<p><strong>Interactive Mode</strong>:</p>
<ul>
<li>Use the command <code>run</code> to execute another program.</li>
<li>Type anything else to exit the interpreter.</li>
</ul>
</li>
</ol>
</body>
</html>
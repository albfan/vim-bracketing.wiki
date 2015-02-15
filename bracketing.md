Stephen Riehm's bracketing system
=================================

Last Updated: Thu 20 Jan, 2000

© Copyright: Stephen Riehm, 1991

------------------------------------------------------------------------

Proposition:
------------

Whenever you type a bracket or quote, you normally want the matching bracket or quote as well, and if you forget it, then you're going to have problems later.

Proposed Solution:
------------------

Whenever you type a bracket or quote, have your editor type the matching one for you.

**Note:** mapping these macros directly to the characters themselves is a *bad idea<sup>tm</sup>* - use macro names which aren't going to be confused with normal text. (Think about what happens when you *cut'n'paste*, or when you actually want to type a single bracket. i.e.: *`if( x == "(" )`* )

------------------------------------------------------------------------

The system:
-----------

The system essentially has two parts:

**Bracket Insertion Macros**  
Macros for inserting matching pairs of brackets. These macros also take care of any formatting, indenting etc, and set a jump point just after the inserted text.

**The Jump Point**  
A simple text marker left just after each inserted pair of brackets etc. to help automate cursor positioning after you have filled the text between the brackets. One macro simply positions the cursor at the next jump point. Sounds trivial, and it is, but it saves a lot of key strokes.

Both parts are needed for this system to work.

The macros:
-----------

**Note:** All macros presented here have been developed for [vim](http://www.vim.org/), however, there is no reason why they shouldn't be applicable to any other editor you happen to like. The creation of suitable macros for your favourite editor<sup>tm</sup> is left as an excercise for the reader.

I have found the [Meta/Alt Key](meta.keys.html) to be very useful, as vi doesn't use them by default. The macro files included also include a version of the macros which use double entry to trigger the macros for people stuck on systems which don't support Meta keys properly.

So here's an overview of the macros provided:

<table>
<colgroup>
<col width="25%" />
<col width="25%" />
<col width="25%" />
<col width="25%" />
</colgroup>
<thead>
<tr class="header">
<th align="left">Macro <code>with Meta keys</code></th>
<th align="left">Macro <code>without Meta keys</code></th>
<th align="left">Description</th>
<th align="left">Example</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><strong>DEL</strong></td>
<td align="left"><strong>DEL</strong></td>
<td align="left">Jump to next jump point marker</td>
<td align="left">(the marker is replaced by the cursor)</td>
</tr>
<tr class="even">
<td align="left"><strong>M-'</strong></td>
<td align="left"><strong>''</strong></td>
<td align="left">Single quotes</td>
<td align="left"><strong>'</strong><code>text</code><strong>'</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-&quot;</strong></td>
<td align="left"><strong>&quot;&quot;</strong></td>
<td align="left">Double quotes</td>
<td align="left"><strong>&quot;</strong><code>text</code><strong>&quot;</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-`</strong></td>
<td align="left"><strong>``</strong></td>
<td align="left">Back-quotes</td>
<td align="left"><strong>`</strong><code>text</code><strong>`</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-(</strong></td>
<td align="left"><strong>((</strong></td>
<td align="left">Braces, no padding</td>
<td align="left"><strong>(</strong><code>text</code><strong>)</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-)</strong></td>
<td align="left"><strong>))</strong></td>
<td align="left">Braces, with padding</td>
<td align="left"><strong>(</strong> <code>text</code> <strong>)</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-[</strong></td>
<td align="left"><strong>[[</strong></td>
<td align="left">Brackets, no padding</td>
<td align="left"><strong>[</strong><code>text</code><strong>]</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-]</strong></td>
<td align="left"><strong>]]</strong></td>
<td align="left">Brackets, with padding</td>
<td align="left"><strong>[</strong> <code>text</code> <strong>]</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-{</strong></td>
<td align="left"><strong>{{</strong></td>
<td align="left">Curlies, no padding</td>
<td align="left"><strong>{</strong><code>text</code><strong>}</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-}</strong></td>
<td align="left"><strong>}}</strong></td>
<td align="left">A new block, formatted <em>correctly</em></td>
<td align="left"><pre><code>    {
    text
    }</code></pre></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-&lt;</strong></td>
<td align="left"><strong>&lt;&lt;</strong></td>
<td align="left">Angle brackets, no padding</td>
<td align="left"><strong>&lt;</strong><code>text</code><strong>&gt;</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-&gt;</strong></td>
<td align="left"><strong>&gt;&gt;</strong></td>
<td align="left">Angle brackets, with padding</td>
<td align="left"><strong>&lt;</strong> <code>text</code> <strong>&gt;</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-;</strong></td>
<td align="left"><em>not provided</em></td>
<td align="left">shortcut M-) with trailing ;</td>
<td align="left"><strong>(</strong> <code>text</code> <strong>);</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-\</strong></td>
<td align="left"><strong>)}</strong></td>
<td align="left">short cut for <strong>M-)M-}</strong></td>
<td align="left"><pre><code>( text1 )
    {
    text2
    }
</code></pre></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-h</strong></td>
<td align="left"><em>not provided</em></td>
<td align="left">use the last typed word as a HTML tag, in this example, <code>blockquote</code><strong>M-h</strong> was typed.</td>
<td align="left"><strong>&lt;BLOCKQUOTE&gt;</strong><code>text</code><strong>&lt;/BLOCKQUOTE&gt;</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-r</strong></td>
<td align="left"><em>not provided</em></td>
<td align="left">Enter a URL tag</td>
<td align="left"><strong>&lt;A HREF=&quot;</strong><code>URL</code><strong>&quot;&gt;</strong><code>text</code><strong>&lt;/A&gt;</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-n</strong></td>
<td align="left"><em>not provided</em></td>
<td align="left">Set a HTML named index, for use with <code>&lt;A HREF=&quot;#name&quot;&gt;&lt;/A&gt;</code></td>
<td align="left"><strong>&lt;A NAME=&quot;</strong><code>NAME</code><strong>&quot;&gt;</strong><code>text</code><strong>&lt;/A&gt;</strong></td>
</tr>
<tr class="even">
<td align="left"><strong>M-fM-b</strong></td>
<td align="left"><em>not provided</em></td>
<td align="left">NROFF macro for Bold text</td>
<td align="left"><strong>\fB</strong><code>text</code><strong>\fP</strong></td>
</tr>
<tr class="odd">
<td align="left"><strong>M-fM-i</strong></td>
<td align="left"><em>not provided</em></td>
<td align="left">NROFF macro for Italic text</td>
<td align="left"><strong>\fI</strong><code>text</code><strong>\fP</strong></td>
</tr>
</tbody>
</table>

So what have you gained?
------------------------

The real advantage comes when you are writing code, with lots of nested brackets. To give you a better idea, here's a quick demonstration. Here's a step-by-step example of how to use the macros to enter a typical `if` statement in a perl script: (the cursor position is shown with an **\_** (underscore))

<table>
<tr>
    <th><b>You type:</b></th>
    <th><b>You get:</b></th>
</tr>

<tr>
    <td>
    if <b>&lt;M-\></b>
    </td>

    <td>
    if ( _ )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    -f <b>&lt;M-"></b>
    </td>

    <td>
    if ( -f "_"<b>&laquo;&raquo;</b> )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    $<b>&lt;M-{></b>
    </td>

    <td>
    if ( -f "${_}<b>&laquo;&raquo;</b>"<b>&laquo;&raquo;</b> )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    file<b>&lt;Del&gt;&lt;Del&gt;</b>
    </td>

    <td>
    if ( -f "${file}"_ )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    &nbsp;&amp;&amp; <b>&lt;M-)&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( _ )<b>&laquo;&raquo;</b> )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    $input = <b>&lt;M-<&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( $input = &lt;_&gt;<b>&laquo;&raquo;</b> )<b>&laquo;&raquo;</b> )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    STDIN<b>&lt;Del&gt;&lt;Del&gt;&lt;Del&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;_
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    print<b>&lt;M-;&gt;&lt;M-"&gt;&lt;M-[&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;print( "[_]<b>&laquo;&raquo;</b>"<b>&laquo;&raquo;</b> );<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    TRACE<b>&lt;Del&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;print( "[TRACE]_"<b>&laquo;&raquo;</b> );<b>&laquo;&raquo;</b>
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    &nbsp;Updating $<b>&lt;M-{&gt;</b>file<b>&lt;Del&gt</b>\n<b>&lt;Del&gt;&lt;Del&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;print( "[TRACE] Updating ${file}\n" );_
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}<b>&laquo;&raquo;</b>
    </td>
</tr>

<tr>
    <td>
    <b>&lt;Enter&gt;</b>
    <br>update<b>&lt;M-;&gt;</b>$file, $input<b>&lt;Del&gt;&lt;Del&gt;</b>
    </td>

    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;print( "[TRACE] Updating ${file}\n" );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;update( $file, $input );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}_
    </td>
</tr>

</table>

So what has been simplified? First, there was never a need to check the bracketing! Secondly, there was no need to do any formatting - the cursor keys were never used! Keystrokes were also saved. (126 reduced to 95 - not counting shift and meta keys).

But there's more! What if you only want the trace output if a trace variable is set? Try this! (only the bold characters are a part of the macro set - the rest are normal vim commands)

<table>

<tr>
    <th><b>You type:</b></th>
    <th><b>You get:</b></th>
</tr>

<tr>
    <td>/trace&lt;Enter&gt;</td>
    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;print( "[_TRACE] Updating ${file}\n" );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;update( $file, $input );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}
    </td>
</tr>

<tr>
    <td>V<b>&lt;M-\&gt;</b></td>
    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;_( <b>&laquo;&raquo;</b> )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print( "[TRACE] Updating ${file}\n" );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
    <br>&nbsp;&nbsp;&nbsp;&nbsp;update( $file, $input );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}
    </td>
</tr>

<tr>
    <td>if<b>&lt;Del&gt;</b>$trace&lt;Esc&gt;</td>
    <td>
    if ( -f "${file}" && ( $input = &lt;STDIN&gt; ) )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;{
    <br>&nbsp;&nbsp;&nbsp;&nbsp;if( $trace_ )
    <br>&nbsp;&nbsp;&nbsp;&nbsp;print( "[TRACE] Updating ${file}\n" );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;update( $file, $input );
    <br>&nbsp;&nbsp;&nbsp;&nbsp;}
    </td>
</tr>

</table>

I could make it more complicated if you like :-)

"Are they *Modeless*?", Did I hear you ask?
-------------------------------------------

Well, almost :-)

Most of these macros are defined for insert mode and visual mode. For example: you can insert a new set of quotes when in insert mode by using the **\<M-"\>** macro, or you can quote *after the fact* by selecting the words you want quoted in visual mode, and then hitting **\<M-"\>**. (it even works over multiple lines!)

The **\<Del\>** macro can be used in command mode or in insert mode, either way, you jump to the next marker and are left in insert mode. You can bounce on the **\<Del\>** key to clean up any left over markers - when it beeps (leaving you in command mode!) there are no more markers in the file (do you have `wrapscan` turned on too? If not - you might need to go to the top of the file and try again to be certain)

A quick HTML example
====================

In HTML things are a little different. For convenience, the **\<M-h\>** macro uses the current word as the html tag. Thus, to type a new heading, you might try: `h1<M-h>heading<Del>`.

But there are problems!
-----------------------

Sadly! *After the fact* html*ifying* can't (at the moment) prompt you for a html tag to put at the start and end of the highlighted text, so you have to do it yourself. Yet another *what you type isn't what you get* example, lets have some fun with a disfunctional line:

now highlight **fun** with vim's visual mode commands, and then hit **\<M-h\>**, you get: (cursor position is shown by the **\_** (underscore))

now all you have to do is fill in the tag at the start and the end, the following keystrokes will now turn the fun on strong:

or, as html would show it:

Making your own Forms
=====================

To create your own forms, use the macro **\<M-DEL\>** to insert a new jump marker. You can type text between the markers, and this text will be printed on the command line when the user jumps to that marker. ie:

         Name:       «user's name»
         Address:    «user's address»
         Account:    «user's bank account number :-)»

For further examples of forms, see the [../templates/](../templates/) directory.

**Tip:** If you already have a common set of templates, try highlighting the parts you would normally replace and then using **\<M-Del\>** - the text you highlighted automatically appears between the markers.

The next step - installation
----------------------------

Installation of the macros is quite simple - really :-) Just follow these easy steps:

1.  Descide which macros you want:
    **Unix**  
    Find out if you can use Meta keys. If you can, you'll want `bracketing.meta.vim`, otherwise you'll either want `bracketing.no-meta.vim` or perhaps you'ld like to contrive your own key bindings based on `bracketing.vim.template`

    **Windows/Mac:**  
    `bracketing.meta.vim` should do the trick. (only use the macros in vim-bracketing-mac on Macs - the generic macros wont work well!)

2.  copy the above mentioned file to your home directory, and call it: `.bracketing.vim`. You'll also need to copy **`bracketing.base.vim`** to your home directory. (call it **`.bracketing.base.vim`** perhaps)
3.  Edit your copy of **`bracketing.vim`**. You should check the following:
    -   check that the
        source bracketing.base.vim

        line will access the right file. (On Unix and Windows you'll need the full pathname, on Mac's you can just use the file name if it's in the same directory)

    -   Are all the macros you want mapped to key bindings? (check the **`bracketing.vim`** file - where all the key-mappings are made)

4.  You may like to check the settings at the top of `bracketing.base.vim` (autoindent, cindent, etc.)
5.  Edit your `.vimrc` (Windows: \_vimrc, Mac: vimrc) file to include the bracketing macros. You'll need something like:

    - Unix:
        source ~/.bracketing.vim
    - Windows:
        source c:\_bracketing.vim
    - Mac:
        source bracketing.vim

6.  Start a new vim process and try them out!

## Signoff

Well, you should now have an insight as to how these macros work together - they are orthogonal, easy to remember, easy to type (if you have Meta keys) and quite flexible. They are also free, and more or less unsupported. (if you send me an e-mail I'll probably answer)

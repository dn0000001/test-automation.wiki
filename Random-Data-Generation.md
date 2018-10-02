**NOTE**:  This is based on an older version of datainstaller.  Some of generators have switched the parameters.  **THIS NEEDS TO BE UPDATED**.

The class **datainstiller.data.DataGenerator** is responsible for random data generation. There are the following generaters (Name - Alias):
* AddressGenerator - ADDRESS
* AlphaNumericGenerator - ALPHANUMERIC
* CustomListGenerator - CUSTOM_LIST
* DateGenerator - DATE
* HumanNameGenerator - HUMAN_NAMES
* WordGenerator - WORD
* NumberGenerator - NUMBER
* File2ListGenerator - FILE2LIST

#Examples:
<p><code>&lt;user-profile-do&gt;</code><br>
&nbsp;&nbsp;<code>&lt;aliases&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- Any Sex Name --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;firstName&gt;$[HUMAN_NAMES('null','{A}')]&lt;/firstName&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- Surname --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;lastName&gt;$[HUMAN_NAMES('null','{S}')]&lt;/lastName&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- Number between 200 inclusive and 999 exclusive with format "000" --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;areaCode&gt;$[NUMBER('200,999','000')]&lt;/areaCode&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- Address format of street number + ' ' + street name + ' ' + city + ' ' + province code + ' ' + country  --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;address&gt;$[ADDRESS('{#} {S}, {T} {K}, {C}','null')]&lt;/address&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- 3 words, first word starts with uppercase 2nd and 3rd words are start with lowercase --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;tagLine&gt;$[WORD('|A| {b} {c}','null')]&lt;/tagLine&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- Date from 2016/01/01 inclusive to 2016/12/31 exclusive in format dd MMM yyyy --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;date1&gt;$[DATE('2016/01/01|2016/12/31|yyyy/MM/dd','dd MMM yyyy')]&lt;/date1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;!-- Pick aaa or bbb or ccc --&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;custom1&gt;$[CUSTOM_LIST('null', 'aaa, bbb, ccc')]&lt;/custom1&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>&lt;/aliases&gt;</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>...</code><br>
<code>&lt;/user-profile-do&gt;</code><br></p>

<h1>
<a id="user-content-patterns-for-generators" class="anchor" href="#patterns-for-generators" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>Patterns for Generators:</strong><br>
</h1>

<p><strong>Note:</strong> Generators can only be defined in the alias node.<br></p>

<h2>
<a id="user-content-addressgenerator---address" class="anchor" href="#addressgenerator---address" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>AddressGenerator - ADDRESS</strong><br>
</h2>

<p><code>{C} - country</code><br>
<code>{#} - street number</code><br>
<code>{S} - street name</code><br>
<code>{T} - city</code><br>
<code>{P} - province name</code><br>
<code>{K} - province code</code><br>
<code>{O} - postal code</code><br>
<br>Example:<br>
$[ADDRESS('{#} {S}, {T} {K}, {C}','null')]<br></p>

<h2>
<a id="user-content-alphanumericgenerator---alphanumeric" class="anchor" href="#alphanumericgenerator---alphanumeric" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>AlphaNumericGenerator - ALPHANUMERIC</strong><br>
</h2>

<p><code>(a)..(z) - lower-case letter</code><br>
<code>(A)..(Z) - upper-case letter</code><br>
<code>[a]..[Z] - digit between 0-9</code><br>
<code>|a|..|z| - lower-case letter or number</code><br>
<code>|A|..|Z| - upper-case letter or number</code><br>
<code>{a}..{Z} - any-case letter or number</code><br>
<strong>Note:</strong> Same symbol represents same letter Ex: '(a)(b){a}[z][Z][z]' - 'drd101' or 'xwx828'<br>
<br>Example:<br>
$[ALPHANUMERIC('{a}{b}{c}{d}{e}', 'null')]<br></p>

<h2>
<a id="user-content-customlistgenerator---custom_list" class="anchor" href="#customlistgenerator---custom_list" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>CustomListGenerator - CUSTOM_LIST</strong><br>
</h2>

<p>$[CUSTOM_LIST('null', '{item1}, {item2}, {itemN}')]<br>
<strong>Note:</strong> Items are separated by a comma<br>
<br>Example:<br>
$[CUSTOM_LIST('null', 'aaa, bbb, ccc')]<br></p>

<h2>
<a id="user-content-dategenerator---date" class="anchor" href="#dategenerator---date" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>DateGenerator - DATE</strong><br>
</h2>

<p>$[DATE('{from_date_inclusive}|{to_date_exclusive}|{date_input_format}', '{date_return_format}')]<br>
<strong>Note:</strong> For date format patterns see <a href="http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html">SimpleDateFormat</a><br>
<br>Example:<br>
$[DATE('2016/01/01|2016/12/31|yyyy/MM/dd','dd MMM yyyy')]<br></p>

<h2>
<a id="user-content-humannamegenerator---human_names" class="anchor" href="#humannamegenerator---human_names" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>HumanNameGenerator - HUMAN_NAMES</strong><br>
</h2>

<p><code>{F} - Female Name</code><br>
<code>{M} - Male Name</code><br>
<code>{A} - Any Sex Name</code><br>
<code>{S} - Surname</code><br>
<br>Example:<br>
$[HUMAN_NAMES('null','{S}')]<br></p>

<h2>
<a id="user-content-wordgenerator---word" class="anchor" href="#wordgenerator---word" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>WordGenerator - WORD</strong><br>
</h2>

<p><code>{A}-{Z} or {a}-{z}:  Replaced by random English word, if tag contains upper-case letter word will be in upper-case and if tag contains lower-case letter word will be in lower-case</code><br>
<code>[A]-[z]:  Replaced by random English word, with random letter casing</code><br>
<code>|A|-|z|:  Replaced by capitalized random English word</code><br>
<code>{A:0-9}-{Z:0-9} or {a:0-9}-{z:0-9}: Replaced by number (1-9) of upper-case or lower-case characters from the start of random English word, if number is 0 then replaced word will have random number between 1 to 9 of characters.</code><br>
<code>[A:0-9]-[Z:0-9] - Replaced by number (1-9) of random letter casing characters from the end of random English word, if number is 0 then replaced word will have random number between 1 to 9 of characters</code><br></p>

<p><strong>Additional rules:</strong><br>
Same tag in pattern will be replaced by the same word<br>
Ex: {A},{A} - 'SLEEP,SLEEP', {c:3}{c:3} - 'tortor', [B:2][B:2] - 'POPO'<br>
[A] and {A} are not replaced by the same word<br>
<br>Example:<br>
$[WORD('|A| {b} {c}','null')]<br></p>

<h2>
<a id="user-content-numbergenerator---number" class="anchor" href="#numbergenerator---number" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>NumberGenerator - NUMBER</strong><br>
</h2>

<p>$[NUMBER('{min inclusive},{max exclusive}','{format}')]<br>
<strong>Note:</strong> For format patterns see <a href="https://docs.oracle.com/javase/7/docs/api/java/text/DecimalFormat.html">DecimalFormat</a><br>
<br>Example:<br>
$[NUMBER('200,999','000')]<br></p>

<h2>
<a id="user-content-file2listgenerator---file2list" class="anchor" href="#file2listgenerator---file2list" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a><strong>File2ListGenerator - FILE2LIST</strong><br>
</h2>
<p>$[FILE2LIST('null', '{text_file}')]<br>
<strong>Note:</strong> This generator should not really be used.  The file must be a text file and it will return a random line from the file.<br></p>

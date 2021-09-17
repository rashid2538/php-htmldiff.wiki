The following is the output from demo/index.php found in the download (not using any CSS enhancement).
<BR><BR>
Use CSS on ins and del tags to enhance the output

<pre>
ins {
   background-color:#CAECCA;
}
del {
   background-color:#EEA2A2;
}
</pre>

<BR><BR><HR>
<h2>Old html</h2><p><i>This is</i> some sample text to <strong>demonstrate</strong> the capability of the <strong>HTML diff tool</strong>.</p>
                                <p>It is based on the <b>Ruby</b> implementation found <a href="http://github.com/myobie/htmldiff">here</a>. Note how the link has no tooltip</p>
                                <table cellpadding="0" cellspacing="0">
                                <tbody><tr><td>Some sample text</td><td>Some sample value</td></tr>
                                <tr><td>Data 1 (this row will be removed)</td><td>Data 2</td></tr>
                                </tbody></table>
                                Here is a number 2 32

<h2>New html</h2><p>This is some sample <strong>text to</strong> demonstrate the awesome capabilities of the <strong>HTML <u>diff</u> tool</strong>.</p><br><br>Extra spacing here that was not here before.
                                <p>It is <i>based</i> on the Ruby implementation found <a title="Cool tooltip" href="http://github.com/myobie/htmldiff">here</a>. Note how the link has a tooltip now and the HTML diff algorithm has preserved formatting.</p>
                                <table cellpadding="0" cellspacing="0">
                                <tbody><tr><td>Some sample <strong>bold text</strong></td><td>Some sample value</td></tr>
                                </tbody></table>
                                Here is a number 2 <sup>32</sup>


<h2>Compared html</h2><p><ins class="mod">This is</ins> some sample <strong class="diffmod"><ins class="mod">text to</ins></strong> <ins class="mod">demonstrate</ins> the <del class="diffmod">capability</del><ins class="diffmod">awesome capabilities</ins> of the <strong>HTML <u class="diffmod"><ins class="mod">diff</ins></u> tool</strong>.</p><br class="diffmod"><br><ins class="mod"><ins class="diffins">Extra spacing here that was not here before.</ins>
                                <p>It is <i class="diffmod"><ins class="mod">based</ins></i> on the <ins class="mod">Ruby</ins> implementation found <a title="Cool tooltip" href="http://github.com/myobie/htmldiff">here</a>. Note how the link has <del class="diffmod">no</del><ins class="diffmod">a</ins> tooltip<ins class="diffins"> now and the HTML diff algorithm has preserved formatting.</ins></p>
                                <del class="diffdel">
                                </del><table cellpadding="0" cellspacing="0">
                                <tbody><tr><td>Some sample <strong class="diffmod"><ins class="mod"><ins class="diffins">bold </ins>text</ins></strong></td><td>Some sample value</td></tr><tr class="diffmod"><td><del class="diffdel">Data 1 (this row will be removed)</del></td><td><del class="diffdel">Data 2</del></td></tr>
                                </tbody></table>
                                Here is a number 2 <sup class="diffmod"><ins class="mod">32</ins></sup></ins></body>
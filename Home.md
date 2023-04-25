## Welcome to the Stylo manual!

(developing)

### What is it?

Stylo is one of the dynamic parsers (base Markdown) with possibility of client programming. It is written as a part of Umklaidet (web game engine).

### What components of parse?

|Input|Output|Description|
|---|---|---|
|<pre>\[\[Test.Test(33)\]\]</pre>|\<div>\<script>Test.Test(33);\</script>\</div>|Run function (without ID).|
|<pre>\[\[test:Test.Test(33)\]\]</pre>|\<div id="test">\<script>Test.Test(33);\</script>\</div>|Run function (with ID).|
|<pre>\[\[\[test-test-test\]\]\]</pre>|\<div id="test-test-test">|Open DIV block|
|<pre>\[\[\[\/\]\]\]</pre>|\</div>|Close DIV block|
|// Test|[empty line]|Comment|
|---|\<hr/>|Line|
|\!\[Test](test.jpg)|\<img src='test.jpg' alt='Test' />|Add image|
|\[Test](test.jpg)|\<a href='test'>Test<\/a>|Add outer anchor|
|\[Test](test.jpg)|\<a href='test'>Test<\/a>|Add outer anchor|
|\[Test]{test}|\<a class='button-trigger' href='javascript:void(0)' data-key='test'>Test<\/a>|Add inner anchor for programming (see. [Triggering](#Triggering))|
|##### test|\<h5>test\</h5>|Add header (5)|
|#### test|\<h4>test\</h4>|Add header (4)|
|### test|\<h3>test\</h3>|Add header (3)|
|## test|\<h2>test\</h2>|Add header (2)|
|# test|\<h1>test\</h1>|Add header (1)|
|\_\_test\_\_|\<i>test\</i>|Italic text|
|\*\*test\*\*|\<b>test\</b>|Bold text|
|\%\%test\%\%|\<s>test\</s>|Strike out text|
|^^test^^|\<u>test\</u>|Underline text|
|-[ ] test|\<input type='checkbox' readonly> test|Unchecked text|
|-[x] test|\<input type='checkbox' checked='checked' readonly> test|Checked text|

### Triggering

Click at inner anchors' handler:

<pre>
Stylo.Trigger.add(function (data, a) {
    $('.stylo-block').hide();
    $('#' + data).show();
});
Stylo.Trigger.initialize();
</pre>
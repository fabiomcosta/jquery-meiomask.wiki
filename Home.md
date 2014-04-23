<script src="/meiomask/jquery.js"></script><script src="/meiomask/jquery.metadata.js"></script><script src="https://raw.github.com/fabiomcosta/jquery-meiomask/master/jquery.meio.mask.min.js" type="text/javascript"></script>
<script type="text/javascript"><!--
  jQuery(function($) {
    $('input[type="text"]').setMask();
  });
// --></script>

<a title="meioMask for Mootools!" href="/projects/moomeiomask">meioMask for Mootools!</a>

<a title="meioMask's page at jquery.com" href="http://plugins.jquery.com/project/meiomask">meioMask's page at jquery.com</a>

<a title="meioMask's Git project page" href="http://github.com/fabiomcosta/jquery-meiomask/tree/master">meioMask's Git project page</a>

<h2>Menu</h2>
<ul>
	<li><a title="Download it!" href="#mm_download">Download it!</a></li>
	<li><a title="Features" href="#mm_features">Features</a></li>
	<li><a title="Compatibility" href="#mm_compatibility">Compatibility</a></li>
	<li><a title="Usage" href="#mm_usage">Usage</a></li>
	<li><a title="Options" href="#mm_options">Options</a></li>
	<li><a title="FixedChars" href="#mm_fixedchars">FixedChars</a></li>
	<li><a title="Rules" href="#mm_rules">Rules</a></li>
	<li><a title="Masks" href="#mm_masks">Masks</a></li>
	<li><a title="Demos" href="#mm_demos">Demos</a>
<ul>
	<li><a title="Standalone" href="#mm_standalone">Standalone</a></li>
	<li><a title="With Metadata Plugin" href="#mm_metadata">With Metadata Plugin</a></li>
	<li><a title="Paste Feature Demo" href="#mm_paste">Paste Feature</a></li>
	<li><a title="Change on-the-fly" href="#mm_change_on_the_fly">Change on-the-fly</a></li>
	<li><a title="The $.mask.string() Function" href="#mm_mask_string">The $.mask.string() Function</a></li>
	<li><a title="Applied to a Readonly Input" href="#mm_readonly">Applied to a Readonly Input</a></li>
	<li><a title="The Callbacks" href="#mm_callback">The Callbacks</a></li>
	<li><a title="Signed Reverse Masks" href="#mm_signed">Signed Reverse Masks</a></li>
	<li><a title="'repeat' mask type" href="#mm_repeatmask">The 'repeat' Mask Type</a></li>
</ul>
</li>
	<li><a title="Changelog" href="#mm_changelog">Changelog</a></li>
	<li><a title="License" href="#mm_license">License</a></li>
	<li><a title="Post a Comment" href="#respond">Post Comment</a></li>
</ul>
<h2 id="mm_download">meioMask download</h2>
<ul>
	<li><a title="Download it!" href="https://raw.github.com/fabiomcosta/jquery-meiomask/master/jquery.meio.mask.js">Download meioMask</a></li>
	<li><a title="Download it!" href="https://raw.github.com/fabiomcosta/jquery-meiomask/master/jquery.meio.mask.min.js">Download meioMask minified (YUI Compressor)</a></li>
</ul>
<p>Encoding is important if you are going to use the mask with special characters like Ã¡Ã©Ã£ (rule '@', see below for more). If you are going to allow these characters at your masked inputs and your page enconding is not UTF8, then you should add the charset attribute with value UTF8 to your script tag, like so:</p>
[sourcecode lang='html']<script type="text/javascript" src="jquery.meiomask.js" charset="utf-8"></script>[/sourcecode]
<h2 id="mm_features">meioMask features</h2>
<ul>
	<li>Accepts paste event;</li>
	<li>Has fixed and reverse mask types ( allow number mask );</li>
	<li>You can still use your hotkeys and others (ex: ctrl+t, ctrl+f5, TAB ...);</li>
	<li>Supports <a href="http://docs.jquery.com/Plugins/Metadata/metadata">metadata</a> plugin;</li>
	<li>Works with iPhone;</li>
	<li>Allow default values;</li>
	<li>Has callbacks for invalid inputs, valid and overflow;</li>
	<li>Has function to mask strings;</li>
	<li>And much more!</li>
</ul>
<h2 id="mm_compatibility">meioMask compatibility</h2>
<p>meioMask has been tested with jQuery 1.7.2 on all major browsers:</p>
<ul>
	<li>Firefox2, Firefox3, Firefox3.5 (Win, Mac, Linux);</li>
	<li>IE6, IE7, IE8 (Win);</li>
	<li>Chrome (Win, Mac, Linux);</li>
	<li>Safari3.2, Safari4 (Win, Mac, iPhone, yes, it supports iPhone!);</li>
	<li>Opera (Win, Mac, Linux).</li>
</ul>
<h2 id="mm_usage">meioMask usage</h2>
<p>It's a snap to use:</p>
[sourcecode lang='html']<!-- include jquery library and meioMask plugin -->
<script type="text/javascript" src="jquery.js"></script>
<script type="text/javascript" src="jquery.meiomask.js" charset="utf-8"></script>
<script type="text/javascript">
  // call setMask function on the document.ready event
  jQuery(function($) {
    $('input[type="text"]').setMask();
  });
</script>[/sourcecode]
<h2 id="mm_options">meioMask options</h2>
It just has the options bellow that will be applyed by default if you don't specify any.
[sourcecode lang='javascript']$.mask.options = {
  attr: 'alt',              // an attr to look for the mask name or the mask itself
  mask: null,               // the mask to be used on the input
  type: 'fixed',            // the mask of this mask
  maxLength: -1,            // the maxLength of the mask
  defaultValue: '',         // the default value for this input
  textAlign: true,          // to use or not to use textAlign on the input
  selectCharsOnFocus: true, //selects characters on focus of the input
  setSize: false,           // sets the input size based on the length of the mask (work with fixed and reverse masks only)
  autoTab: true,            // auto focus the next form element
  fixedChars: '[(),.:/ -]', // fixed chars to be used on the masks.
  onInvalid: function(){},
  onValid: function(){},
  onOverflow: function(){}
};[/sourcecode]
<h2 id="mm_fixedchars">meioMask fixed characters</h2>
FixedChars, as the name says, are the fixed characters that you will have on your mask. For example if you mask is '99/99/99' you will probably want to have the '/' to be a fixedChar. So the fixedChars value can be '[/]'.

By default meiomask has some fixed characters that can be used to make the masks. You can change the regular expression that matches the fixed chars by changing the 'fixedChars' string. The default one is '[(),.:/ -]'.
<h2 id="mm_rules">meioMask rules</h2>
Rules are symbolic characters that match a certain regular expression. meioMask has some defined rules but you may add yours to the rules object.

Making masks will be explained further, and you'll understand how to glue all this stuff :P.

meioMask defined rules:
[sourcecode lang='javascript']$.mask.rules = {
  'z': /[a-z]/,
  'Z': /[A-Z]/,
  'a': /[a-zA-Z]/,
  '*': /[0-9a-zA-Z]/,
  '@': /[0-9a-zA-ZÃ§Ã‡Ã¡Ã Ã£Ã©Ã¨Ã­Ã¬Ã³Ã²ÃµÃºÃ¹Ã¼]/
};[/sourcecode]
<p class="red">!! There are still the number rules. They will be created 'on-the-fly' so if you create a rule that is a number it will be overwritten!</p>

Number rules are:
[sourcecode lang='javascript']$.mask.rules = {
  '0': /[0]/,
  '1': /[0-1]/,
  '2': /[0-2]/,
  '3': /[0-3]/,
  '4': /[0-4]/,
  '5': /[0-5]/,
  '6': /[0-6]/,
  '7': /[0-7]/,
  '8': /[0-8]/,
  '9': /[0-9]/
};[/sourcecode]
<h2 id="mm_masks">meioMask masks</h2>
Defined masks:
[sourcecode lang='javascript']$.mask.masks : {
  'phone'	      : { mask : '(99) 9999-9999' },
  'phone-us'	      : { mask : '(999) 9999-9999' },
  'cpf'		      : { mask : '999.999.999-99' },
  'cnpj'	      : { mask : '99.999.999/9999-99' },
  'date'	      : { mask : '39/19/9999' }, //uk date
  'date-us'	      : { mask : '19/39/9999' },
  'cep'		      : { mask : '99999-999' },
  'time'	      : { mask : '29:69' },
  'cc'		      : { mask : '9999 9999 9999 9999' }, //credit card mask
  'integer'	      : { mask : '999.999.999.999', type : 'reverse' },
  'decimal'	      : { mask : '99,999.999.999.999', type : 'reverse', defaultValue: '000' },
  'decimal-us'	      : { mask : '99.999,999,999,999', type : 'reverse', defaultValue: '000' },
  'signed-decimal'    : { mask : '99,999.999.999.999', type : 'reverse', defaultValue : '+000' },
  'signed-decimal-us' : { mask : '99,999.999.999.999', type : 'reverse', defaultValue : '+000' }
}[/sourcecode]
You may add yours to the $.mask.masks Object. Like this:
[sourcecode lang='javascript']$.mask.masks.msk = {mask: '999'}[/sourcecode]
This code will add a mask called 'msk' to the masks Object. Now you can use an input with the 'attr' atribute set to this new mask. Like this:

<script type="text/javascript"><!--
  (function($) {
    $.mask.masks.msk = {mask: '999'};
  })(jQuery);
// --></script>

<form action="index_submit" method="get"> <fieldset>
<legend>Input with the 'msk' Mask</legend>

<label for="msk">Msk:</label>

<input id="msk" alt="msk" type="text" /> [sourcecode lang='html']<input type="text" alt="msk" />[/sourcecode]

</fieldset>
</form>All the <a href="#mm_options">options</a> from the plugin are accepted to be used at a mask you define.

If you want to add more than one mask it will be better to do this:
[sourcecode lang='javascript']$.mask.masks = $.extend($.mask.masks, {
  msk:         { mask: '999' },
  other_msk:   { mask: '6666' },
  another_one: { mask: '7777', type:'reverse' }
});[/sourcecode]
You can put any other <a title="options" href="#mm_options">options</a> on a new mask that you create (fixedChars for example.)
<h2 id="mm_demos">meioMask demos</h2>
<h3 id="mm_standalone">standalone</h3>
<form action="index_submit" method="get"> <fieldset>
<legend>Example form with defined masks</legend>

<label for="cpf">Credit Card:</label>

<input id="cc" alt="cc" name="cc" type="text" /> [sourcecode lang='html']<input type="text" id="cc" name="cc" alt="cc" />[/sourcecode]
<label for="time_example">Time:</label>

<input id="time_example" alt="time" type="text" /> [sourcecode lang='html']<input type="text" id="time_example" alt="time" />[/sourcecode]
<label for="decimal">Decimal number:</label>

<input id="decimal" alt="decimal" name="some_name" type="text" value="12345" /> [sourcecode lang='html']<input type="text" id="decimal" value="12345" name="some_name" alt="decimal" />[/sourcecode]

</fieldset>
</form>
<h2 id="mm_paste">meioMask paste feature demo</h2>
We now will see the paste feature of this plugin, and how nice it is. I want you to copy some texts and paste them on the input. You'll see that it just pastes what is corret for the field.

<form action="index_submit" method="get"> <fieldset>
<legend>Example form for the paste feature</legend>
<label for="cpf">Phone example:</label>

copy:  <strong>1234567890</strong> and paste at the input
copy:  <strong>(12) 3456-7890</strong> and paste at the input
copy:  <strong>12abcdef34567890</strong> and paste at the input

<input id="phone" alt="phone" name="phone" type="text" /> [sourcecode lang='html']<input type="text" id="phone" name="phone" alt="phone" />[/sourcecode]

</fieldset>
</form>They will all give the same result! Imagine your visitor using it! It's the way he want's it to be!
<h3 id="mm_metadata">with metadata plugin</h3>
You can always change metadata plugin settings. See they're page for more information.

<a href="http://docs.jquery.com/Plugins/Metadata/metadata">Metadata Plugin page</a>

Metadata will always overwrite the 'attr' value. Look these examples to make it more clear.

<form action="index_submit" method="get"> <fieldset>
<legend>Example form with masks using metadata plugin</legend>

<label for="metadata1">Mask '555-666':</label>

<input id="metadata1" class="{mask:'555-666'}" alt="(99) 666" type="text" /> <span>metadata overwrote the '(99) 666' mask set at alt attribute</span>
[sourcecode lang='html']<input type="text" id="metadata1" class="{mask:'555-666'}"  alt="(99) 666" />[/sourcecode]
<label for="metadata1">Mask '555-666':</label>

<input id="metadata1" class="{mask:'555-666'}" alt="phone" type="text" /> <span>metadata overwrote the 'phone' mask set at alt attribute</span>
[sourcecode lang='html']<input type="text" id="metadata1" class="{mask:'555-666'}"  alt="phone" />[/sourcecode]
<label for="cpf">Mask '666-888':</label>

<input class="teste {mask:'666-888'}" name="some_name" type="text" /> [sourcecode lang='html']<input type="text" class="{mask:'666-888'}" />[/sourcecode]

</fieldset>
</form>
<h3 id="mm_change_on_the_fly">change mask on-the-fly</h3>
<form action="index_submit" method="get"> <fieldset>
<legend>Example form with the change-on-the-fly feature</legend>

<label for="change_mask">Mask '(99) 666':</label>

<input id="change_mask" alt="(99) 666" maxlength="10" type="text" /> [sourcecode lang='html']<input type="text" id="change_mask" alt="(99) 666" maxlength="10" />[/sourcecode]
<ul>
	<li><a onclick="jQuery('#change_mask').setMask('***:***').val('');return false;" href="#">Change mask to '***:***'</a></li>
	<li><a onclick="jQuery('#change_mask').setMask('(aaa) **-9999').val('');return false;" href="#">Change mask to '(aaa) **-9999'</a></li>
	<li><a onclick="jQuery('#change_mask').unsetMask().val('');return false;" href="#">unset the mask</a></li>
</ul>
You can use it like you do with most of jQuery functions, chaining other functions. At this example the code for the first button is:
[sourcecode lang='javascript']$('#change_mask').setMask('***:***').val('');[/sourcecode]
This code sets the mask for all the elements that matches the selector '#change_mask' to '***:***' and then set it's value to ''.

</fieldset>
</form>
<h3 id="mm_mask_string">mask string example</h3>
<form action="index_submit" method="get"> <fieldset>

<legend>Example that shows the $.mask.string() function</legend>

<label for="dumb_input">Enter any input:</label>

<input id="dump_input" type="text" /> <em id="masked_string"></em>
[sourcecode lang='html']<input type="text" id="dump_input" />[/sourcecode]
<ul>
	<li><a id="lmask_string1" href="#">Mask input value to '99/99/99'</a></li>
	<li><a id="lmask_string2" href="#">Mask input value to 'phone'</a></li>
	<li><a id="lmask_string3" href="#">Mask input value to {mask:'999.999,999',type:'reverse'}</a></li>
</ul>
[sourcecode lang='javascript']				(function($) {
$('#lmask_string1').click(function(){
$('#masked_string').text( 'Masked value: "'+$.mask.string( $('#dump_input').val(), '99/99/99' )+'"' );
return false;
});
$('#lmask_string2').click(function(){
$('#masked_string').text( 'Masked value: "'+$.mask.string( $('#dump_input').val(), 'phone' )+'"' );
return false;
});
$('#lmask_string3').click(function(){
$('#masked_string').text( 'Masked value: "'+$.mask.string( $('#dump_input').val(), {mask:'999.999,999',type:'reverse'} )+'"' );
return false;
});
})(jQuery);[/sourcecode]<script type="text/javascript"><!--
				(function($) {
					$('#lmask_string1').click(function(){
						$('#masked_string').text( 'Masked value: "'+$.mask.string( $('#dump_input').val(), '99/99/99' )+'"' );
						return false;
					});
					$('#lmask_string2').click(function(){
						$('#masked_string').text( 'Masked value: "'+$.mask.string( $('#dump_input').val(), 'phone' )+'"' );
						return false;
					});
					$('#lmask_string3').click(function(){
						$('#masked_string').text( 'Masked value: "'+$.mask.string( $('#dump_input').val(), {mask:'999.999,999',type:'reverse'} )+'"' );
						return false;
					});
				})(jQuery);
// --></script>

</fieldset>
</form>
<h3 id="mm_readonly">read-only inputs</h3>
<form action="index_submit" method="get"> <fieldset>
<legend>Example that shows a readonly input working as it should (some plugins breaks this!)</legend>

<label for="readonly_input">Mask '999.999.999,99':</label>

<input alt="decimal" readonly="readonly" type="text" /> [sourcecode lang='html']<input type="text" readonly="readonly" alt="decimal" />[/sourcecode]

</fieldset>
</form>
<h3 id="mm_callback">callbacks example</h3>
<form action="index_submit" method="get"> <fieldset>
<legend>Example with a input and defined callbacks</legend>

<label for="cb_test_input">Mask '99.99-99/99':</label>

<input id="cb_test_input" type="text" /><em id="cb_alerts"></em>
[sourcecode lang='html']<input type="text" id="cb_test_input" />[/sourcecode]
And the javascript:
[sourcecode lang='javascript']			$('#cb_test_input').setMask({mask:'99.99-99/99',defaultValue:'000',
onInvalid:function(c,nKey){
$('#cb_alerts').text('You can\'t input "'+c+'" in here. It\'s keynumber is "'+nKey+'".');
$(this).css('background','red');
},
onValid: function(c,nKey){
$('#cb_alerts').text('"'+c+'" is ok. It\'s keynumber is "'+nKey+'".');
$(this).css('background','#40FF3F');
},
onOverflow: function(c,nKey){
$('#cb_alerts').text("You can't enter more characters but your input might be ok!");
$(this).css('background','green');
}
});[/sourcecode]
<script type="text/javascript"><!--
	$('#cb_test_input').setMask({mask:'99.99-99/99',defaultValue:'000',
		onInvalid:function(c,nKey){
			$('#cb_alerts').text('You can\'t input "'+c+'" in here. It\'s keynumber is "'+nKey+'".');
			$(this).css('background','red');
		},
		onValid: function(c,nKey){
			$('#cb_alerts').text('"'+c+'" is ok. It\'s keynumber is "'+nKey+'".');
			$(this).css('background','#40FF3F');
		},
		onOverflow: function(c,nKey){
			$('#cb_alerts').text("You can't enter more characters but your input might be ok!");
			$(this).css('background','green');
		}
	});
// --></script>

</fieldset>
</form>
<h3 id="mm_signed">signed masks example</h3>
<form action="index_submit" method="get"> <fieldset>
<legend>Example with signed masks ('-' and '+' keys will change they're signal)</legend>

<label for="signed_mask1">Mask 'signed-decimal':</label>

<input alt="signed-decimal" type="text" /> [sourcecode lang='html']<input type="text" alt="signed-decimal" />[/sourcecode]
<label for="signed_mask2">Mask 'signed-decimal' with negative value at input:</label>

<input alt="signed-decimal" type="text" value="-4445" /> [sourcecode lang='html']<input type="text" value="-4445" alt="signed-decimal" />[/sourcecode]
<label for="signed_mask3">Mask '999.999,99', reverse, with defaultValue='-000' (this example uses the metadata plugin):</label>

<input class="{mask:'99,999.999',type:'reverse',defaultValue:'-000'}" type="text" /> [sourcecode lang='html']<input type="text" class="{mask:'99,999.999',type:'reverse',defaultValue:'-000'}" />[/sourcecode]

</fieldset>
</form>
<h3 id="mm_repeatmask">'repeat' mask type example</h3>
This mask makes it possible to have values with infinite or defined length in a input. It doesn't support fixedChars.

<form action="index_submit" method="get"> <fieldset>
<legend>Input with a mask of type repeat</legend>

<label for="repeat_mask1">Mask '9' (this example uses the metadata plugin):</label>

<input class="{mask:'9', type:'repeat'}" type="text" /> [sourcecode lang='html']<input type="text" class="{mask:'9', type:'repeat'}" />[/sourcecode]

<label for="repeat_mask2">Mask '9' with maxLength 7 (this example uses the metadata plugin):</label>

<input class="{mask:'9', type:'repeat', 'maxLength': 7}" type="text" /> [sourcecode lang='html']<input type="text" class="{mask:'9', type:'repeat', 'maxLength': 7}" />[/sourcecode]

</fieldset></form>Note: both the attribute maxLength and the option maxLength will work for setting the max length for the repeat mask.
<h3 id="mm_unmaskedval">$().unmaskedVal example (deprecated)</h3>
!!! This function has been deprecated, because it does not work correctly for all the masks but it should be easy for you to implement yours. !!!
This function removes all the <a title="FixedChars" href="#mm_fixedchars">FixedChars</a> from the value of the input and returns it.

<form action="index_submit" method="get"> <fieldset>
<legend>Click on the link to see the unmaskedVal return</legend>

<input id="unmasked_input" alt="decimal" type="text" value="3456" /><em id="unmasked_string"></em>
[sourcecode lang='html']<input type="text" value="3456" alt="decimal" id="unmasked_input" />[/sourcecode]
<ul>
	<li><a onclick="jQuery('#unmasked_string').html( jQuery('#unmasked_input').unmaskedVal() );return false;" href="#">Get the unmasked value from the input</a></li>
</ul>
This link has this code:
[sourcecode lang='html']<a onclick="jQuery('#unmasked_string').html( jQuery('#unmasked_input').unmaskedVal() );return false;" href="#">Get the unmasked value from the input</a>[/sourcecode]

</fieldset>
</form>
<h2 id="mm_changelog">Changelog</h2>
v1.1.2
<ul>
  <li>Set defaultValue property of the input. This fixes the behavior of the reset button on forms. Now the value will be reseted to the masked value;</li>
  <li>Ã¢ÃªÃ´ were added to the '@' rule;</li>
  <li>Fix for the auto-tab feature, it now focus just on visible form elements;</li>
  <li>Added setSize option. It sets the input size based on the length of the mask (work with fixed and reverse masks only).</li>
</ul>
v1.1.1
<ul>
  <li>Fixed caret bug on 'repeat' masks;</li>
  <li>Fixed keyup event on fixed masks, it is now firing propertly;</li>
  <li>Added selectCharsOnFocus option;</li>
  <li>Added textAlign option.</li>
</ul>
v1.1
<ul>
	<li>Mask type 'infinite' is now called 'repeat' (using 'infinite' still works but it is deprecated). It now allows a maxLenght value to be set. MaxLength can be set by the maxLength attribute of the element or the maxLength option;</li>
	<li>You can easily set an autoTab option that will focus the next form element when the masked input is totally filled. It is true by default but you can put a jQuery selector string to match the next element you want to be focused.</li>
	<li>Deprecated 'unmaskVal' function. This function is too buggy... works for most cases but not all. The best way to unmask a value is by doing it yourself;</li>
	<li>The fixedChars option is not global anymore, giving more flexibility for the masks;</li>
	<li>'phone-us' mask is now '(999) 999-9999';</li>
	<li>Correctly fires the onChange event on reverse masked inputs.</li>
</ul>
v1.0.4
<ul>
	<li>New mask type 'infinite', it allows infinite values at masks. See demos for a better understanding;</li>
	<li>Added new function 'unmaskVal' that returns the input value without the mask. See demos for a better understanding;</li>
	<li>Removed a serious bug at IE that was fixing the caret at the end of the input;</li>
</ul>
v1.0.3
<ul>
	<li>Callback functions now receive the char number as it second parameter, so it is possible to detect exactly which key has been pressed;</li>
	<li>Added the signed masks. It only works with the reverse mask. See demos for more details;</li>
	<li>iPhone support improved. iPhone now works 100% better than the 1.0.2 version. I'ts logic have been changed, and now it's working with full features. :P</li>
</ul>
v1.0.2
<ul>
	<li>Added input callbacks: onInvalid, onValid and onOverflow;</li>
	<li>Added support for default values;</li>
	<li>Can now be used like $().setMask({});</li>
	<li>Added the function $.mask.string(string,mask) that will mask a string (see demos);</li>
	<li>Now the value of the input is masked at the time the mask is applyed to it.</li>
</ul>
v1.0.1
<ul>
	<li>Added support for iphone;</li>
	<li>Removed a bug where a fixed char would be replaced by an inputed one.</li>
</ul>
v1.0
<ul>
	<li>Initial release.</li>
</ul>
<h2 id="mm_license">License</h2>
All this documentations and examples are under <a href="http://www.opensource.org/licenses/mit-license.php">the Open Source MIT License</a>.

The MIT License

Copyright (c) 2008 FÃ¡bio Miranda Costa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
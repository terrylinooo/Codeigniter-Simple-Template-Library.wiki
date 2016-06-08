You can add 'async' to the fourth parameter.

* base_url is URL helper function.
```
$this->layout->add_js_files(array('bootstrap.min.js', 'script.js'), base_url('assets/js'), 'footer', 'async');
```
Output
```
<script src="http://localhost/assets/js/bootstrap.min.js" async></script>
<script src="http://localhost/assets/js/script.js" async></script>
```
* Without async or defer, browser will run your script immediately, before rendering the elements that's below your script tag.
* With async (asynchronous), browser will continue to load the HTML page and render it while the browser load and execute the script at the same time.
* With defer, browser will run your script when the page finished parsing. (not necessary finishing downloading all image files. This is good.)
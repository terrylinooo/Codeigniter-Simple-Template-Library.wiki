## In Controller
File path: `application/controllers/Demo.php`
 ```php
class Demo extends CI_Controller
{
    public function __construct()
    {
        parent::__construct();
        $this->load->library('Layout');
    }
    public function index()
    {
        // Load view into a variable for importing javascript

        $data['cookie_name'] = 'democookie';
        $data['cookie_value'] = 'test';
        $data['cookie_domain'] = 'example.org';

        $js_text_footer = $this->load->view('footer_javascript', $data, true);
        $this->layout->add_js_rawtext($js_text, 'footer');

        $body_data['content'] = 'This is an example';

        $this->load->view('header.php');
        $this->load->view('body.php', $body_data);
        $this->load->view('footer.php');
    }
}
 ```

## In View
File path: `application/view/footer_javascript.php`

 ```javascript
var d = new Date();
d.setTime(d.getTime()+(7*24*60*60*1000));
var expires = "expires="+d.toUTCString();
document.cookie = "<?= $cookie_name ?>=<?= $cookie_value ?>;domain=.<?= $cookie_domain ?>;"+expires;
 ```
-------------------------
## Output result:
 ```html

...................... ignore content ...................
<script>

var d = new Date();
d.setTime(d.getTime()+(7*24*60*60*1000));
var expires = "expires="+d.toUTCString();
document.cookie = "democookie=test;domain=.example.org;"+expires;

</script>
</body>
</html>
 ```

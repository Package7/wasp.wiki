To access the Pages functions you first need to load the model inside your controller.

`$this->load->model('Pages_Model');`

After this you will be able to access the Pages model via $this->Pages_Model->method();

To get an array of all pages you can use the following piece of code:

`if($this->Pages_Model->get_pages()) {`
     `$pages = $this->Pages_Model->result;`
`}`
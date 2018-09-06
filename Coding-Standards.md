# **Coding Standards**

PMST project follows the [Codeigniter standards](https://github.com/bcit-ci/CodeIgniter) for PHP files, which everyone is encouraged to read. We will not merge a pull request if finds with coding standard errors.

Some quick links to various coding standards:
*   [PHP](https://www.codeigniter.com/user_guide/search.html?q=php&check_keywords=yes&area=default)
*   [Javascript](https://www.codeigniter.com/user_guide/search.html?q=javascript&check_keywords=yes&area=default#)
*   [CodeIgniter User Guide](https://www.codeigniter.com/user_guide/index.html)

## **PHP Version**

The minimum supported PHP version for PMST is 5.3.3, which is loosely in line with the  [minimum version of PHP supported by Codeigniter](https://www.codeigniter.com/user_guide/general/requirements.html). Code that does not run on PHP 5.3 and greater will not be merged.

### 
**CSS Best Practice**

*   Use tools such as CSSLint to check your css [http://csslint.net/](http://csslint.net/) (it will hurt your feelings, but help you code better)
*   avoid inline css at all costs
*   use lowercase letters and dashes to separate multiple word classes
*   always prefix your module class names that are specific to the module with modulename-, or module-submodulename-
*   class out fieldsets & fieldnames such as .islandora-mods-description
*   use the semantic approach to naming, like classes that illustrate a certain meaning of the element such as .main and .sidebar-one as opposed to presentational or structural naming methods like .right-bar .left-content
*   utilize standard classes drupal uses, such as .odd, .even, .clearfix, .title, .element-invisible, .element-hidden, .tabs (see all of the system.*.css files in d7/modules/system/ for available class names)
*   use multiple css selector classes in the same element, both generic and specific.. example panels/view output `<div class="panel-pane pane-views pane-slideshow">...</div>`

### 
**HTML CODES**

Text area
```
<!-- Textarea -->
<div class="col-lg-12 form-group"> <!-- or <div class="col-lg-6 form-group"> -->
   <label>Some text here</label> 
   <a class="btn-sm btn-default" data-toggle="tooltip" data-placement="right" title="SomeTextHere"><i class="glyphicon glyphicon-comment"></i></a>
   <div>                 
      <textarea oninput="eylem(this, this.value)" class="form-control elasticteste" id="someIdHere" name="someNameHere" required="true"></textarea>  
   </div>
</div>
```

Tooltip
```
<!-- Tooltip-->
   <a class="btn-sm btn-default" data-toggle="tooltip" data-placement="right" title="SomeTextHere"><i class="glyphicon glyphicon-comment"></i></a>
```

## 
**References**

Please refer to the [User Guide - Codeigniter](https://www.codeigniter.com/user_guide/) For more information.

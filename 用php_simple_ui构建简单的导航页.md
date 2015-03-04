Welcome to the dutter wiki!

```php
<?php 

require_once('./php_simple_ui.php');

$nav = array(
	'校园门户' => 'http://portal.dlut.edu.cn/',
	'教务处' => 'http://teach.dlut.edu.cn/',
	'网上学习中心' => 'http://opac.lib.dlut.edu.cn/',
	'图书馆' => 'http://opac.lib.dlut.edu.cn/',
	'创院' => 'http://chuangxin.dlut.edu.cn/',
	'邮箱' => 'http://mail.dlut.edu.cn/',
	'PT江湖' => 'http://www.dutpt.com/',
);
$page = new ui_JMPage('主页');
$page ->header ->append(new ui_JMDom('navbar',$nav));

echo new ui_jQueryMobile($page);

```
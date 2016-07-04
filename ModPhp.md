If you are using mod_php (quite common on development localhosts), remember to edit your .htaccess file, because settings under

```apacheconf
<IfModule mod_php5.c>
```

will not be set. You can leave that block in case of reverting to PHP 5, but add something like this one too:

```apacheconf
<IfModule mod_php7.c>
    php_value memory_limit 256M
    php_value max_execution_time 18000
    php_flag session.auto_start off
</IfModule>
```
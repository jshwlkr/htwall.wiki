    <Files .htaccess>
    Order Allow,Deny
    Deny from all
    </Files>
Denies outside access to the .htaccess file itself.  Should always be in your .htaccess file.

    chmod .htaccess files 644
Automatically changes the permissions on your .htaccess file.  This rule isn't necessarily crucial, but your .htaccess file should always have a CHMOD setting of at least 644.

    Options All -Indexes
Disables direct browsing of directories.  Not necesasrily crucial, but more often then not you want to disable directory browsing.

    RewriteCond %{QUERY_STRING} (environ(?!ment)|localhost|mosconfig)
    RewriteCond %{QUERY_STRING} (etc/passwd|etc%2Fpasswd) 
    RewriteCond %{QUERY_STRING} boot\.ini
Block attempts with the phrases "environ" (but not "environment"), "localhost", "msconfig", "etc/passwd", and "boot.ini". If you attempt to write some kind of article, blog post, comment, etc with these words in the body or title you may have difficulties submitting or viewing your content.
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
    RewriteCond %{QUERY_STRING} (menu|mod|path|tag)\=\.?/?
    RewriteCond %{QUERY_STRING} boot\.ini

Block attempts with the phrases "environ" (but not "environment"), "localhost", etc. If you attempt to write some kind of article, blog post, comment, etc with these words in the body or title you may have difficulties submitting or viewing your content. These largely block malisicous attempts at scanning your web environemnt.

    RewriteCond %{QUERY_STRING} \.\./

Block attempts at mucking around in your directories. Trying to post some kind of directory structure via plain text might meet with failure.

    RewriteCond %{QUERY_STRING} (\=\\%27$|\=\\\'$)

Blocks attempts of the type "\\=\\\\".

    RewriteCond %{QUERY_STRING} (\'[0-9]\'\s*?=\s*?\'[0-9]\'|\'[0-9]\'\s*?%3D\s*?\'[0-9]\')
    RewriteCond %{QUERY_STRING} ([0-9]\s*?=\s*?[0-9]|[0-9]\s*?%3D\s*?[0-9])

Block attempts at sql injection of the kind "x=y", with x and y being some kind of integer. Would block any attempt at something similar in legitimate content.

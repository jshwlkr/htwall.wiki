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

    RewriteCond %{QUERY_STRING} \.\./
Block attempts at mucking around in your directories. Trying to post some kind of directory structure via plain text might meet with failure.

     RewriteCond %{QUERY_STRING} (\=\\%27$|\=\\\'$)
Blocks attempts of the type "\=\\".

	 RewriteCond %{QUERY_STRING} (\'[0-9]\'\s*?=\s*?\'[0-9]\'|\'[0-9]\'\s*?%3D\s*?\'[0-9]\')
	 RewriteCond %{QUERY_STRING} ([0-9]\s*?=\s*?[0-9]|[0-9]\s*?%3D\s*?[0-9])
Block attempts at sql injection of the kind "x=y", with x and y being some kind of integer. Would block any attempt at something similar in legitimate content.

     RewriteCond %{QUERY_STRING} \*
Blocks any use of the "\*" character. May be a little extreme in some instances, but prevents a large range of sql injections. Though, this will cause problems if you're trying to use the "\*" legitimately via plain text.


    RewriteCond %{QUERY_STRING} (<script>|%3Cscript%3E)
Block attempts at injecting javascript via the "\<script>" element. If you attempt to write some kind of article using with a plain text encoded "\<script>" element you may have difficulties with your content.
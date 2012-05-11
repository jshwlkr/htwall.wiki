Experiencing Markdown issues, don't copy and paste anything from the wiki directly. Explanations are still good, but regular expressions are little wonky is some places. 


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
    RewriteCond %{QUERY_STRING} (etc/passwd|etc%2Fpasswd) 
    RewriteCond %{QUERY_STRING} boot\.ini
Block attempts with the phrases "environ" (but not "environment"), "localhost", etc. If you attempt to write some kind of article, blog post, comment, etc with these words in the body or title you may have difficulties submitting or viewing your content. These largely block malisicous attempts at scanning your web environemnt.

    RewriteCond %{QUERY_STRING} \.\./
Block attempts at mucking around in your directories. Trying to post some kind of directory structure via plain text might meet with failure.

     RewriteCond %{QUERY_STRING} (\=\\%27$|\=\\\'$)
Blocks attempts of the type "\=\\".

	 RewriteCond %{QUERY_STRING} (\'[0-9]\'\s*?=\s*?\'[0-9]\'|\'[0-9]\'\s*?%3D\s*?\'[0-9]\')
	 RewriteCond %{QUERY_STRING} ([0-9]\s*?=\s*?[0-9]|[0-9]\s*?%3D\s*?[0-9])
Block attempts at sql injection of the kind "x=y", with x and y being some kind of integer. Would block any attempt at something similar in legitimate content.

     RewriteCond %{QUERY_STRING} (user%2Bchar%28[0-9]*%29|user%2Bchar\([0-9]*\)|user\+char\([0-9]*\)|user\schar\([0-9]*\)|user%2520char\([0-9]*\)|user%20char\([0-9]*\)) [NC,OR]
Block queries of the kind "user char(x)" and their variations. Would block something similar in legitimate content.

     RewriteCond %{QUERY_STRING} \*
Blocks any use of the "\*" character. May be a little extreme in some instances, but prevents a large range of sql injections. Though, this will cause problems if you're trying to use the "\*" legitimately via plain text.

    RewriteCond %{QUERY_STRING} (length\(.*\)|length%28.*%29|len\(.*\)|len%28.*%29)
Block queries of the kinf "length(x)" or "len(x)" and their variations. Would block something similar in legitimate content.

    RewriteCond %{QUERY_STRING} (aND|SELECT|XoR|SeAo1)
Blanket rule for various sql injections. These can be hard to target, as they tend to be common words, but I've seen a lot of strange capitilization that is easily targeted (so make sure not to use the "NC" tag). I suspect this happens because of some widely distributed injection script with lazy capitilization, so the effectiveness of this rule may be temporary. "SeAo1" is a small exception, as I have no idea what it is (if anything) but seems to be dummy text attached to various injection attempts.

    RewriteCond %{QUERY_STRING} (<script>|%3Cscript%3E)
Block attempts at injecting javascript via the "\<script>" element. If you attempt to write some kind of article using with a plain text encoded "\<script>" element you may have difficulties with your content.

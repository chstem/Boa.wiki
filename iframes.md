# Embed Webpages with iframes

The endpoints may be embedded into an existing conference website using iframes. This is mainly of interest for Registration and Abstract Submission. To automatically match the iframe's height, some javascript is required, e.g.:

```
<iframe src="<URL>/register" id="iframe1"  style="width: 100%;"frameborder="0" scrolling="no"></iframe>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
<script src="<URL>/static/jquery.responsiveiframe.onclick.js"></script>
<script>
    ;(function($){
        $(function(){
        $('#iframe1').responsiveIframe({ xdomain: '*'});
        });
    })(jQuery);
</script>
```

Don't forget to replace the two `<URL>` placeholders.
```
{{ collections.all[0].template.templateData.globalData | debugpretty('global') | safe }}
```
# Shortcodes Images

Return an image url 
```
{% imageurl img="/upload/cyber.png" width=[800] %}

```
To be used for an css background 

```
<div class="bg-cover h-16" style="background-image:url({% imageurl img="/upload/cyber.png", width=[800] %})"></div>
```

Return the image as a picture
```
{% image
        img="/upload/cyber.png",
        width=[100, 200, 400],
        formats=['webp']
%} #}

```


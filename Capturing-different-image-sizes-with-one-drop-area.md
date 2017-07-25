# Capturing different image sizes with one drop area

This method expects you have at least 2 image data types under your data model (e.g `image`, `image_thumbnail`).

Followed by in your element.tpl layout:

```html
<figure class="image">
  {% if editmode %}
    {% assign image = element.image %}
    {% assign imageObj = '{"url": "' | append: image | append: '"}' | escape %}
    <div class="drop-picture" data-image-object="{{ imageObj }}"></div>
  {% else %}
    <img src="{{ element.image }}" alt="{{ element.title }}">
  {% endif %}
</figure>

{% editorjsblock %}
  
  <script src='{{ site.static_asset_host }}/libs/edicy-tools/latest/edicy-tools.js'></script>
  <script type="text/javascript">
    var pictureDropArea = new Edicy.ImgDropArea($('.drop-picture'), {

      change: function(data) {

        var sizes = data.imageSizes.reverse();
        var large_sizes = sizes.filter(function(image) { return image.width >= 1200 });
        var block_sizes = sizes.filter(function(image) { return image.width >= 600 });
        var image_large = large_sizes.length ? large_sizes[0] : data;
        var image_block = block_sizes.length ? block_sizes[0] : data;
        
        Edicy.jQuery.ajax({
          url: '/admin/api/elements/{{ element.id }}',
          type: 'PUT',
          dataType: 'json',
          data: {
            element: {
              values: {
                image: image_large.url, 
                image_thumbnail: image_block.url
              }
            }
          }

        })
      }

    });

  </script>
{% endeditorjsblock %}
```

And in your elements.tpl layout:

```html
<div class="column">
  <div class="image"><img src="{{ image_thumbnail }}" alt="Image"></div>
</div>
```
## Menu 

foo.njk
```
{% from 'macro/menuitems.macro.njk' import menuitems %}

<nav>
  <ul>
    {%- for entry in collections.all | eleventyNavigation(eleventyNavigation.key) %}
      {{ menuitems(entry, page) }}
    {%- endfor -%}
  </ul>
<nav>
<hr>


```
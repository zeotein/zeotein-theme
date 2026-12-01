# Theme patch for Orbit (live theme 188199928021)

Two small additions. Neither changes a product, price or discount.

## 1. Append to the end of `snippets/zt-try-domain-redirect.liquid`

```liquid
{% comment %} Black Friday ended 30 Nov: the two Black Friday product pages send visitors to Shop Cacao. Products stay active for subscriber renewals. {% endcomment %}
{%- if request.page_type == 'product' and product.handle contains 'black-friday' -%}
  <script>window.location.replace('/pages/shop-cacao' + window.location.search);</script>
  <meta http-equiv="refresh" content="0;url=/pages/shop-cacao">
{%- endif -%}
{% render 'zt-guarantee-line' %}
```

Check first that `layout/theme.cacao-lp-bf.liquid` renders `zt-try-domain-redirect` in its head
(the Black Friday bag page uses that layout). If it does not, add the same block there.

## 2. New file `snippets/zt-guarantee-line.liquid`

```liquid
{%- if request.page_type == 'product' -%}
  {%- liquid
    assign zt_g_unit = ''
    if product.handle contains 'sticks-7'
      assign zt_g_unit = 'pack'
    elsif product.handle contains 'sticks-30'
      assign zt_g_unit = 'box'
    endif
  -%}
  {%- if zt_g_unit != '' -%}
    <style>
      html body #MainContent .product__info-container:has(.zt-7d--pdp) .zt-trust__guarantee { display: flex !important; }
    </style>
    <script>
      (function () {
        var unit = {{ zt_g_unit | json }};
        function fix() {
          var els = document.querySelectorAll('#MainContent .zt-trust__guarantee, #MainContent summary');
          for (var i = 0; i < els.length; i++) {
            var w = document.createTreeWalker(els[i], NodeFilter.SHOW_TEXT, null);
            var n;
            while ((n = w.nextNode())) {
              if (n.nodeValue.indexOf('your first bag') > -1) {
                n.nodeValue = n.nodeValue.replace('your first bag', 'your first ' + unit);
              }
            }
          }
        }
        document.addEventListener('DOMContentLoaded', function () {
          fix();
          [600, 1500, 3000, 6000].forEach(function (t) { setTimeout(fix, t); });
        });
      })();
    </script>
  {%- endif -%}
{%- endif -%}
```

Cleaner alternative for part 2: edit the source directly. The guarantee line is in
`snippets/zt-buybox-tidy.liquid` ("covers your first bag of any protein blend"), and the rule hiding
it on 7-day pages is `#MainContent .product__info-container:has(.zt-7d--pdp) .zt-trust__guarantee { display: none !important; }`.

## Check after
- `/products/30-day-cacao-bulk-bag-black-friday` and `/products/30-day-cacao-stick-packs-black-friday` land on `/pages/shop-cacao`.
- 30 stick pack pages say "first box"; 7 stick pack pages show the line and say "first pack"; bag page still says "first bag".

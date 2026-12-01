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

## 3. iPad header: menu overlaps the search, account and cart icons

Cause: the full menu shows from 750px up, but it needs about 1200px to fit beside the icons.
Between 750px and 1199px (every iPad, portrait and landscape) the last menu items sit under the icons.

Fix: use the existing menu-button layout up to 1199px. Add this CSS wherever the `zt-header` styles live
(or in any stylesheet/snippet loaded on every page). Tested against the live site at 768, 834, 1024,
1180, 1199 and 1200px wide, including opening the menu drawer.

```css
/* Tablet header (750px to 1199px): the full menu does not fit beside the icons, so use the menu button layout */
@media screen and (min-width: 750px) and (max-width: 1199px) {
  #header-component.zt-header.header .header__column { display: contents !important; }
  #header-component.zt-header.header .header__drawer { display: flex !important; grid-area: menu; justify-self: start; }
  #header-component.zt-header.header .header-menu,
  #header-component.zt-header.header .dropdown-localization,
  #header-component.zt-header.header .header__columns .search-action--hidden-on-menu { display: none !important; }
  #header-component.zt-header.header .header__columns {
    min-height: 64px; padding-inline: 24px; align-items: center; justify-content: stretch; column-gap: 8px;
    grid-template-columns: 40px auto minmax(16px, 1fr) 40px 40px 40px !important;
    grid-template-areas: "menu logo . search account cart" !important;
  }
  #header-component.zt-header.header .header__columns .header-logo { grid-area: logo; justify-self: start; margin: 0 8px 0 0; max-width: none; }
  #header-component.zt-header.header .header__columns .search-action--hidden-on-drawer { grid-area: search; justify-self: center; display: flex; }
  #header-component.zt-header.header .header__columns .account-button { display: inline-flex; grid-area: account; justify-self: center; }
  #header-component.zt-header.header .header__columns a.action__cart,
  #header-component.zt-header.header .header__columns [data-testid="cart-drawer-trigger"] { grid-area: cart; justify-self: center; }
  #header-component.zt-header.header .header__columns .header__icon--menu { justify-content: flex-start; padding-inline: 0; }
}
```

## 4. One reviews section on single-ingredient product pages

Problem: the reviews section (`zt_pdp_reviews`) shows three store quote cards and then the Judge.me
list right under it, so reviews appear twice. On pages with one product review (pumpkin seed protein)
the list is a single review with a sort filter.

Fix: `handoff/zt-reviews-one-section.liquid` (in this repo). Save it as
`snippets/zt-reviews-one-section.liquid` and render it once on product pages, for example at the end
of the `zt_pdp_reviews` section. What it does:

- Puts this product's own Judge.me reviews (4 and 5 stars, read from the data Judge.me already loads
  on the page) into the same purple cards, ahead of the store quote cards.
- Turns the cards into one row that moves on its own every 4.5 seconds, pauses on hover or touch, and
  can be swiped. It respects the reduced-motion setting.
- Hides the Judge.me list behind one link under the row ("Write a review", or "See all N reviews or
  write one"), so nothing is lost.
- Only runs where both the quote cards and the Judge.me list exist. Blend pages are untouched.

Tested by injecting it on the live pumpkin seed page at 1366px and 390px: 4 cards, auto-advance
works, the link opens and closes the Judge.me list, no script errors.

To give the row more to rotate through, add more store quote cards in the section. Two real verified
5-star reviews that fit the copy rules (no health claims):

- Josh Moon, Zeotein Vegan: "Great taste and mixes very well"
- Elsie U., Zeotein Cacao: "I love knowing I'm getting a high quality protein without sugar and other
  additives. I mix mine with coconut milk, a dash of cinnamon and couple drops peppermint oil. Drink it
  warm. So yum!"

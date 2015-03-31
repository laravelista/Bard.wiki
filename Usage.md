**Framework agnostic approach**

## Creating a Sitemap

```php
use Laravelista\Bard\UrlSet as Sitemap;
use Sabre\Xml\Writer;
use Carbon\Carbon;

$sitemap = new Sitemap(new Writer);

$home = $sitemap->addUrl('http://acme.me');
$home->setPriority(0.8);
$home->setChangeFrequency('hourly');
$home->setLastModification(Carbon::now());
$home->addTranslation("de", 'http://acme.me/de/contact');*/

$sitemap->addUrl(
    'http://acme.me/contact', 
    0.5, 
    null, 
    new DateTime('2015-04-01'), 
    [
        [
            "hreflang" => 'de', 
            'href' => 'http://acme.me/de/contact'
        ]
    ]
);

$sitemap->addUrl('http://acme.me/gallery');

return $sitemap->render();
```

## Creating a Sitemap Index

```php
use Laravelista\Bard\SitemapIndex;
use Sabre\Xml\Writer;
use Carbon\Carbon;

$sitemapIndex = new SitemapIndex(new Writer);

$sitemapIndex->addSitemap('http://acme.me/sitemap-tags.xml');

$events = $sitemapIndex->addSitemap('http://acme.me/sitemap-events.xml');
$events->setLocation('http://acme.me/sitemap-events2.xml');
$events->setLastModification(Carbon::now());

$sitemapIndex->addSitemap(
    'http://acme.me/sitemap-people.xml', 
    Carbon::now()
);

$sitemapIndex->addSitemap(
    'http://acme.me/sitemap-comments.xml', 
    new DateTime('2015-04-01')
);


return $sitemapIndex->render();
```
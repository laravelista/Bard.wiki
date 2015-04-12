I'd like to show you how to use the API for each class: `Sitemap`, `Sitemap Index`, `Url` and `UrlSet`.

## SitemapIndex

This is the class that you would want to use if you were creating a sitemap index.

```
use Laravelista\Bard\SitemapIndex;
use Sabre\Xml\Writer;

$sitemapIndex = new SitemapIndex(new Writer);
```

#### `addSitemap($location, $lastModification = null)`

This will add a sitemap to sitemap index. 

- **`$location`** is required and it must be a valid URL.
- **`$lastModification`** is optional and you can use [Carbon](http://carbon.nesbot.com/) to set the date.

```
$sitemapIndex->addSitemap('http://acme.me/sitemap-tags.xml');
```

This method also return the instance of class `Sitemap`. If you want to know what you can do with that instance see [here](https://github.com/laravelista/Bard/wiki/Learn-the-API#sitemap).

**Example:**

```
$tags= $sitemapIndex->addSitemap('http://acme.me/sitemap-tags.xml');
```

#### `generate()`

You will probably not use this method, but if you insist you will get the sitemap index XML output in string type.

```
return $sitemapIndex->generate();
```

#### `render()`

Now this is a method that you will want to use. It returns XML response.

```
return $sitemapIndex->render();
```
## Sitemap

This class is only used from `SitemapIndex` class as a returned object from `addSitemap` method. *See [above](https://github.com/laravelista/Bard/wiki/Learn-the-API#addsitemaplocation-lastmodification--null).*

#### `setLocation($url)`

This will validate given URL and set it as sitemap location.

```
$tags->setLocation('http://acme.me/sitemap-tags-index.xml');
```

#### `setLastModification(DateTime $lastModification)`

This method sets the last modification date on sitemap.

```
use Carbon\Carbon;

$tags->setLastModification(Carbon::now());
```
In order to save you some time while dealing with sitemaps in Laravel, Bard comes with special abstract class that has **out of the box methods** for *adding named routes to your sitemap*. Also it comes with methods for *adding translations for given named routes*.


All you have to do is extend `Laravelista\Bard\Laravel\Sitemap` and implement required methods like so:

```php
<?php namespace App\Services;

use Laravelista\Bard\Laravel\Sitemap as Bard;
use LaravelLocalization;

class Sitemap extends Bard {

    /**
     * Use $this->addUrl() to add named route to sitemap.
     * You can also add translations and other properties
     * with the object returned from addUrl() method.
     * You will probably want to add translations.
     *
     * @param $routeName
     * @return mixed
     */
    public function addNamedRoute($routeName)
    {
        $url = $this->addUrl(route($routeName));

        $url->setTranslations($this->getNamedRouteTranslations($routeName));
    }

    /**
     * Implement your own way for getting localized route url.
     *
     * @param $routeName
     * @param $locale
     * @return mixed
     */
    public function getLocalizedUrlForRouteName($routeName, $locale)
    {
        return LaravelLocalization::getLocalizedURL(
            $locale, parse_url(route($routeName) . '/', PHP_URL_PATH)
        );
    }

}
```

And then in your controller you would have something like: 

```php
<?php namespace App\Http\Controllers;

use App\Http\Requests;
use App\Http\Controllers\Controller;

use App\Services\Sitemap;
use Illuminate\Http\Request;
use LaravelLocalization;
use Carbon\Carbon;

class SitemapController extends Controller {

    protected $sitemap;

    function __construct(Sitemap $sitemap)
    {
        $this->sitemap = $sitemap;
    }

    public function generate()
    {
        $this->sitemap->setLocales(
            LaravelLocalization::getSupportedLanguagesKeys()
        );

        $this->sitemap->addNamedRoute('gallery');

        $this->sitemap->addNamedRoutes(['home', 'booking']);

        $this->sitemap->addUrl(
            route('contact'), 
            0.7, 
            'monthly', 
            Carbon::now(), 
            [
                [
                    "hreflang" => 'de', 
                    'href' => route('contact')
                ]
            ]
        );

        $location = $this->sitemap->addUrl(route('location'));
        $location->setPriority(0.8);
        $location->setChangeFrequency('hourly');
        $location->setLastModification(Carbon::now());
        $location->addTranslation("de", route('location'));

        return $this->sitemap->render();
    }


}

```

This example shows you how to use [LaravelLocalization](https://github.com/mcamara/laravel-localization) package to get localized route url's and add translations to your named routes. Also in the `generate` method on the `SitemapController` you can see all possible methods of adding Urls to the sitemap.

**Important** If you have any other logic you want to implement like `addApartments` or `addRealestates` you can add those methods to the above `Sitemap` class and call them in your controller.

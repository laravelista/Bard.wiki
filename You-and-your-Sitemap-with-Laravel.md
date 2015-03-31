## Dependency injection in Laravel

```
use Laravelista\Bard\Sitemap;

class SitemapController {

    protected $sitemap;

    public function __construct(Sitemap $sitemap) 
    {
        $this->sitemap = $sitemap;
    }

}
```

## Resolve out of Service Container IoC in Laravel

```
$sitemap = App::make('Laravelista\Bard\Sitemap')
```
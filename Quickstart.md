### Creating a Converter

To use the default conversions, create a new instance of `AmpConverter`.

```php
use Predmond\HtmlToAmp\AmpConverter;

$converter = new AmpConverter();
$html = '<img src="https://www.placecage.com/c/300/300" width="300" height="300" alt="Crazy Cage!" />';
$ampHtml = $converter->convert($html);
```

Produces the following `$ampHtml` string:

```html
<amp-img
  src="https://www.placecage.com/c/300/300"
  width="300"
  height="300"
  alt="Crazy Cage!"
>
</amp-img>
```

### Customizing the Conversions

If you need to customize conversions or use a non-default amp extension converter packaged with this library, you can customize the `Predmond\HtmlToAmp\Environment` that the converter uses to process conversions.

```php
use Predmond\HtmlToAmp\{Environment,AmpConverter};
use Predmond\HtmlToAmp\Extensions\CloudinaryImageConverter;

$env = Environment::createDefaultEnvironment();
$env->addConverter(new CloudinaryImageConverter());

$converter = new AmpConverter($env);
$html = '<img src="https://www.placecage.com/c/300/300" width="300" height="300" alt="Crazy Cage!" />';
$ampHtml = $converter->convert($html);
```

Converters are covered in more detail (see converters) later on; an example output of using the Cloudinary converter might look like this:

```html
<amp-img
    src="http://res.cloudinary.com/demo/image/fetch/h_300,w_300/http://www.placecage.com/c/600/600" width="600" height="600" sizes="(min-width: 660px) 620px, (min-width: 480px) 605px, 375px"
    srcset="http://res.cloudinary.com/demo/image/fetch/c_limit,e_sharpen,w_700/http://www.placecage.com/c/600/600 620w, http://res.cloudinary.com/demo/image/fetch/c_limit,e_sharpen,w_605/http://www.placecage.com/c/600/600 605w, http://res.cloudinary.com/demo/image/fetch/c_limit,e_sharpen,w_375/http://www.placecage.com/c/600/600 375w" 
    layout="responsive"
    alt="Crazy Cage!"
    attribution=""
>
</amp-img>
```

__Note: The converters and extensions don't have any configuration at this time, but they use decent defaults.__
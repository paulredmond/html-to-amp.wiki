### Working with Converters

Converters are the heart of the HTML to AMP HTML transformation. Converters know how to work with specific HTML tags and mutate them into amp tags when appropriate.

### Converter Events

Each node in the DOM will trigger an event that allows listening converters to assert the node and mutate. The best way to illustrate is with a simple converter example.

```php
<?php

namespace My\Amp\Converters;

use League\Event\EventInterface;
use Predmond\HtmlToAmp\ElementInterface;
use Predmond\HtmlToAmp\Converter\ConverterInterface;

class ImgConverter implements ConverterInterface
{
    public function handleImageTag(EventInterface $event, ElementInterface $element)
    {
        $ampImg = $element->createWritableElement('amp-img');
        $ampImg->setAttribute('src', $element->getAttribute('src'));

        $element->replaceWith($ampImg);

        // You must stop event propagation if the
        // converter replaces an element in the DOM
        $event->stopPropagation();
    }
    
    public function getSubscribedEvents()
    {
        return [
            'img' => ['handleImageTag']
        ]
    }
}
```

The `ConverterInterface` includes the `getSubscribedEvents()` public method. This allows the AmpConverter to subscriber the converter to all `<img/>` attributes in the DOM. Secondly, you need to become very familiar with the `ElementInterface`.
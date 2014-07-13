These are examples of using/extending the adapter.

## Use dashes in URL prefixes

Django REST Framework allows you to customize the prefix for your URLs, e.g.:

```python
router.register('users', viewsets.UserViewSet)
```

In multi-word model names, though, you have to choose between using a dash or an underscore.  ember-django-adapter assumes you will use an underscore, but if you like to use dashes, e.g.:

```python
router.register('school-teachers', viewsets.SchoolTeacherViewSet)
```

you will have to extend the adapter.

First, create a new application adapter:

```console
ember generate django-adapter application
```

This creates `app/adapters/application.js` for you.

_Note that because the new adapter is called "application," it will automatically supersede the addon adapter._

Now, override the `pathForType` method in `application.js`:

```js
import Ember from 'ember';
import DjangoAdapter from './django';

export default DjangoAdapter.extend({
  pathForType: function(type) {
    var dasherized = Ember.String.dasherize(type);
    return Ember.String.pluralize(dasherized);
  }
});
```

Voila!  Your Ember application will now translate multi-worded models using dashes instead of underscores.
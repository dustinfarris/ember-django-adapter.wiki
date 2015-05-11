These are examples of using/extending the adapter.

## Use underscores in URL prefixes

Django REST Framework allows you to customize the prefix for your URLs, e.g.:

```python
router.register('users', viewsets.UserViewSet)
```

In multi-word model names, though, you have to choose between using a dash or an underscore. ember-django-adapter assumes you will use a dash, but if you like to use underscores, you would do the following.

```python
router.register('school_teachers', viewsets.SchoolTeacherViewSet)
```

You will have to extend the adapter.

First, create a new application adapter:

```console
ember generate django-adapter application
```

This creates `app/adapters/application.js` for you.

_Note that because the new adapter is called "application," it will automatically supersede the addon adapter._

Now, override the `pathForType` method in `application.js`:

```js
import Ember from 'ember';
import DjangoAdapter from './drf';

export default DjangoAdapter.extend({
  pathForType: function(type) {
    var underscored = Ember.String.underscore(type);
    return Ember.String.pluralize(underscored);
  }
});
```

Voila! Your Ember application will now translate multi-worded models using underscores instead of dashes.
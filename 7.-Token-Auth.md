## Setup

We've already mentioned twice the `TokenAuthentication` auth method throughout the wiki.

The line of code that enables this authentication class is located withing the `/testapi/settings.py` file:

> `/testapi/settings.py`

```python
INSTALLED_APPS = [
    'rest_framework.authtoken',
]
```

After this, we've added the following signal handler:

> `/testapi/quickstart/signals.py`

```python
@receiver(post_save, sender=settings.AUTH_USER_MODEL)
def create_auth_token(sender, instance=None, created=False, **kwargs):
    if created:
        Token.objects.create(user=instance)
```

This will auto-generate a token for any user upon an account creation event.

Then, add the proper class to any view:

> `/testapi/quickstart/views.py`

```python
class UserViewSet(viewsets.ModelViewSet):
    authentication_classes = (SessionAuthentication, BasicAuthentication, TokenAuthentication)
    permission_classes = (IsAuthenticated,)
    queryset = User.objects.all().order_by('-date_joined')
    serializer_class = UserSerializer
```

This way, token-based authentication will be enabled for the specified view class.

## Obtaining a token

To obtain a user auth token, send a `POST` request to the token generator API endpoint, located at `/api/token` for this project. Remember the `/testapi/urls.py` file:

```python
url(r'^api/token/', token_views.obtain_auth_token),
```

The request should contain a JSON, formatted as below:

```json
{
    "username": "admin",
    "password": "password123"
}
```

Then, the API should respond as follows:

```json
{
    "token": "9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```

## Using the token

After you've obtained your user auth token, simply add the next header to your HTTP requests to any API endpoint with this kind of auth enabled:

```
Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```

### Et voilà !

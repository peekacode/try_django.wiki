Welcome to the try_django wiki!

`django-admin startproject try_django`

Once the folder is open in VS code
`manage.py migrate`
`manage.py createsuperuser`

Create a views.py in folder in try_django where settings.py is present

`from django.http import HttpResponse`

`def home_page(request):`
    `return HttpResponse("<h1> Hello World! </h1>")`

urls.py
`from .views import home_page`
`urlpatterns = [`
    `path('admin/', admin.site.urls),`
    `path('', home_page)`
`]`
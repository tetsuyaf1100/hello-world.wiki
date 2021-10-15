### 準備
centos7.7の場合、sqlite3.7でエラーになるので、sqlite3最新バージョンにしておく  

* 仮想環境作成とDjangoインストール
```
cd
python3 -m venv venv
. venv/bin/activate

pip install django
```

### project作成
```
django-admin startproject mysite
cd mysite

vim mysite/settings.py
ALLOWED_HOSTS = ['*']

python manage.py runserver 0:8000
```

### pollsアプリ作成
```
python manage.py startapp polls
```

* vim polls/views.py  
```
from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")
```

* vim polls/urls.py  
```
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

* vim mysite/urls.py  
```
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('polls/', include('polls.urls')),
    path('admin/', admin.site.urls),
]
```

* 動作確認  
```
python manage.py runserver 0:8000
curl localhost:8000/polls/
```

### TemplateView の使用

* template用意  
```
mkdir -p polls/templates/polls

vim polls/templates/polls/index.html  
{{message}}
```
* vim mysite/settings.py  
templateのパスが見つけられるように、polls.apps.PollsCOnfig追加  
pollsアプリ（ディレクトリ）のapps.pyファイルのPollsConfigクラスを追加  
```
INSTALLED_APPS = [
     'polls.apps.PollsConfig',
```

* vim polls/views.py  
```
from django.shortcuts import render
from django.views import View
from django.views.generic import TemplateView

class IndexView(TemplateView):
    template_name = 'polls/index.html'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['message'] = 'hello_index_page!!'
        return context
index = IndexView.as_view()
```

* 動作確認  
```
python manage.py runserver 0:8000
curl localhost:8000/polls/
```





### 補足
* error  
```
ModuleNotFoundError: No module named 'matplotlib'
```
pip install matplotlib  
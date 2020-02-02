Welcome to the poyo wiki!
```yaml
-----------------------------------------------------------parse_simple
version: 0.0
-----------------------------------------------------------parse_simple
os: linux
-----------------------------------------------------------parse_listdict
files:
  - source: /index.html
    destination: /var/www/html/
  - source: /index.html
    destination: /var/www/html/
-----------------------------------------------------------parse_simple
osxx: ffff
-----------------------------------------------------------parse_section(遇到 parse_section 时，会预测下一行的 indent+2)
hooks:
  ---------------------------------------------------------parse_listdict
  BeforeInstall:
    - location: hooks/env-install
      timeout: 300
      runas: root
  ---------------------------------------------------------parse_listdict
  ApplicationStart:
    - location: hooks/start_server
      timeout: 300
      runas: root
  ---------------------------------------------------------parse_listdict
  ApplicationStop:
    - location: hooks/stop_server
      timeout: 300
      runas: root
```

## 使用

> poyo
```python
import codecs

from poyo import parse_string

with codecs.open("tests/appspec.yml", encoding="utf-8") as ymlfile:
    ymlstring = ymlfile.read()

# 即字符串解析为 dict
config = parse_string(ymlstring)
print config
```

> yaml 库使用，依赖 C 库
```
import yaml

ymlfile = open("./tests/appspec.yml", 'r')
config = yaml.load(ymlfile)
print config

或者
import yaml

ymlfile = open("./tests/appspec.yml", 'r')
ymlstring = ymlfile.read()
config = yaml.load(ymlstring)
print config
```

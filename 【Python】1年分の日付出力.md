```
#!/usr/bin/env python3

import datetime as dt

date = dt.datetime(2020, 1, 1, 0, 0)

for i in range(365):
    print(date)
    date += dt.timedelta(days=1)
```
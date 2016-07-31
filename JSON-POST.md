## Python script
An example python script that sends a JSON POST to the server

```python
import json
payload = {'stat1': 1, 'record_date': '2016-07-31 15:12:27', 'temp': '87.8', 'level': 'H', 'battery': '43.5', 'pg': 1, 'mac_address': '0013A20040C42A47', 'stat2': 1}
r = requests.post("http://example.com/well/", data=payload);
j = json.loads(r.text)
print(j['detail'])
```
This doc provides the details using API with EdgeOS, in case some automation is desirable.

## User authentication

![Screenshot from 2025-02-13 10-14-01](https://github.com/user-attachments/assets/52c4441a-d0b6-4510-8a1c-4ac58926258d)
First head to the menu on the top right, and go to `My Account`.

![Screenshot from 2025-02-13 10-14-26](https://github.com/user-attachments/assets/00ed0d8d-b0e0-45a1-88c3-96a1ef79d167)
You will then find your API token and the expiration time.

Place the API token in your header as shown below with all the API endpoints:

```
curl -H 'Authorization: Bearer <place-your-API-token-here>' \
     -H 'Content-Type: application/json; charset=utf-8'  \
     https://edgeos.sailoi.com/api/v1/list_edges
```

The system will provide you with a new API token when the old one expires. All you need to do is to get the updated one at [https://edgeos.sailoi.com/me](https://edgeos.sailoi.com/me) when it's expired.

## Getting all the available edges

Endpoint: `/api/v1/list_edges`
Method: GET

You are able to get all the edges associated with your account with an API request like this:

```
curl -H 'Authorization: Bearer <place-your-API-token-here>' \ 
     -H 'Content-Type: application/json; charset=utf-8' \
     https://edgeos.sailoi.com/api/v1/list_edges
```

Here is some result example:

```
[
	{
		"edge_id": "ca88-11111111111111111111111111-1cb",
		"name": "Office Mac",
		"status": true,
		"team": "workplace"
	},
	{
		"edge_id": "11ae-00000000000000000000-66031262",
		"name": "AI Machine",
		"status": false,
		"team": "Fmaily NAS"
	}
]
```

## Connect to the edges

You are only able to connect to the edges with `"status": true`, since they are connected to EdgeOS.

Endpoint: `/api/v1/ssh_connect/<edge_id>`
Method: POST

Example:

```
curl -X POST -H 'Authorization: Bearer <place-your-API-token-here>' \
     -H 'Content-Type: application/json; charset=utf-8' \
     https://edgeos.sailoi.com/api/v1/ssh_connect/<edge_id>
```

Result example:

```
{
	"endpoint": "4l0aey.edgeos.sailoi.com",
	"ok": true,
	"port": 7368
}
```

You should then be able to use ssh libs like [paramiko](https://stackoverflow.com/questions/1939107/python-libraries-for-ssh-handling) in python for operation automation. Here comes an example:

```python
import paramiko

ip='4l0aey.edgeos.sailoi.com'
port=7368
username='username'
password='password'

cmd = 'some useful command' 

ssh = paramiko.SSHClient()
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
ssh.connect(ip, port, username, password)

stdin,stdout,stderr=ssh.exec_command(cmd)
outlines=stdout.readlines()
resp=''.join(outlines)
print(resp)

stdin, stdout, stderr = ssh.exec_command('some really useful command')
outlines = stdout.readlines()
resp=''.join(outlines)
print(resp)

```
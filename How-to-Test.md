On Windows using Powershell:

```powershell
$headers = @{
	"Content-Type" = "application/json"
	"Authorization" = "Bearer X"
}
$body = '{"content": "This is a test!"}'

Invoke-WebRequest -Uri "http://localhost:3000/webhook/channelid/webhookid" -Method Post -Headers $headers -Body $body
```
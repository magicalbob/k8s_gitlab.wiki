# Monitoring

## Alerting

Allows your scripts, including asynchronous scripts like user data, to create alerts in gitlab for a project.

### Setup

In Settings -> Monitor -> Alerts one can set up an integration. The monitors can have type `HTTP Endpoint` and `Prometheus`. I have only had success with `HTTP Endpoint` so far. When an integration is created, gitlab gives you a `Webhook URL` and an `Authorization key`. These are visible at any time, to authenticated users.

### Posting Alert.

Having stored the Webhook URL in WEBHOOK_URL, and the Authorization key in AUTHORIZATION_KEY, make this call:

	curl -vf -X POST "$WEBHOOK_URL" \
	      -H "Content-Type: application/json" \
	      -H "Authorization: Bearer $AUTHORIZATION_KEY" \
	      -d @alert.json

The alert.json used here looks like:

	{
	  "version": "4",
	  "groupKey": "{alertname=\"Incident title\"}",
	  "status": "firing",
	  "receiver": "TestMonitor",
	  "groupLabels": {
	    "alertname": "Incident title"
	  },
	  "commonLabels": {
	    "alertname": "Incident title",
	    "severity": "low",
	    "service": "service affected",
	    "monitoring_tool": "value"
	  },
	  "commonAnnotations": {
	    "summary": "Short description of the incident",
	    "description": "Detailed description of the incident"
	  },
	  "externalURL": "http://example.com",
	  "alerts": [
	    {
	      "status": "firing",
	      "labels": {
	        "alertname": "Incident title",
	        "severity": "low",
	        "service": "service affected",
	        "monitoring_tool": "value"
	      },
	      "annotations": {
	        "summary": "Short description of the incident",
	        "description": "Detailed description of the incident"
	      },
	      "startsAt": "2019-09-12T06:00:55Z",
	      "endsAt": "2019-09-12T07:00:55Z",
	      "generatorURL": "http://example.com"
	    }
	  ]
	}



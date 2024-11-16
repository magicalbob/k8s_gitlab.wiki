# To get on to the gitlab server:

	kubectl exec -ti service/gitlab -n gitlab -- bash

	then run `gitlab-rails console`

# Create new root user when one is missing:

	Create a new namespave (if needed):

		root_group = Namespace.create(name: 'root_group', path: 'root_group')

	Create new username root:
		root_user = User.new(username: 'root', email: 'root@example.com', password: 'password', password_confirmation: 'password', name: 'Root User', admin: true, namespace: root_group)
		root_user.save!

		*** password will not be accepted, make more difficult! ***

# Application Settings:

	app_setting = ApplicationSetting.current

# List all projects:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
             "https://gitlab.ellisbs.co.uk/api/v4/projects" |
             jq ".[].name"

	The `jq ".[].name"` returns just the repo names.

# Project Schedules

## List a particular projects schdules:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects/6/pipeline_schedules" | jq .

## List all pipeline schedules:

	This builds on "List all projects". It gets the Id's of all the projects then uses xargs to get the schdules for each project id.

	curl --request GET \
             --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
             "https://gitlab.ellisbs.co.uk/api/v4/projects" |
             jq ".[].id"|xargs -I{} curl --request GET \
             --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
             "https://gitlab.ellisbs.co.uk/api/v4/projects/{}/pipeline_schedules" |
             jq "."

	To get an individual pipeline schedule:

		GET /projects/:id/pipeline_schedules/:pipeline_schedule_id

	just add the schedule id to the end of the route.

## List all pipelines for a particular schedule:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects/6/pipeline_schedules/5/pipelines" |
	     jq "."

## Create a new pipeline schedule of a project.

	POST /projects/:id/pipeline_schedules

	So to create a random time for a pipeline:

		# Generate random hour (0-23) and minute (0-59)
		RANDOM_HOUR=$((RANDOM % 24))
		RANDOM_MINUTE=$((RANDOM % 60))
		
		# Format the cron expression
		CRON_EXPRESSION="$RANDOM_MINUTE $RANDOM_HOUR * * *"
		
		# Run the curl command to create the scheduled job
		curl --request POST \
		     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
		     --form description="Build packages" \
		     --form ref="main" \
		     --form cron="$CRON_EXPRESSION" \
		     --form cron_timezone="UTC" \
		     --form active="true" \
		     "https://gitlab.ellisbs.co.uk/api/v4/projects/1/pipeline_schedules"


# Users:

	List the users:

		curl --request GET \
	             --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	             "https://gitlab.ellisbs.co.uk/api/v4/users" | 
		jq .

# Groups:

	List the groups:

		curl --request GET \
		     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	             "https://gitlab.ellisbs.co.uk/api/v4/groups" |
	             jq "."

		The `jq "."` to make it pretty.

		Add "?search=group-name" to find group "group-name".

# Get list of gitlab metrics from prometheus:

	curl -s 'http://192.168.0.124:9090/api/v1/label/__name__/values' | 
	     jq -r '.data[]' |
	     grep '^gitlab_'

# Runners

## List all runners

```
       curl --request GET \
            --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
            "https://gitlab.ellisbs.co.uk/api/v4/runners/all" \
           |jq .
```

### Attributes

```
- GET /runners/all?scope=online
- GET /runners/all?type=project_type
- GET /runners/all?status=online
- GET /runners/all?paused=true
- GET /runners/all?tag_list=tag1,tag2
```

## Create runner for user

```
       curl --request POST \
            --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
                "https://gitlab.ellisbs.co.uk/api/v4/user/runners?runner_type=instance_type&run_untagged=true&description=untagged"
```

It returns JSON like this:

```
              {
                "id": 16,
                "token": "glrt-xxxxxxxxxxxxxxxxxxxx",
                "token_expires_at": null
              }
```

The `tag_list` argument is a comma separated list

## Run all scheduled jobs

This script finds all the scheduled jobs on a gitlab instance and plays them.

```
#!/bin/bash

# First, get all project IDs
curl --request GET \
     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
     "https://gitlab.ellisbs.co.uk/api/v4/projects?per_page=100" | \
jq -r '.[] | select(.id) | "\(.id) \(.name)"' | \
while read project_id project_name; do
    echo "Checking schedules for project: $project_name (ID: $project_id)"
    
    # Get all pipeline schedules for this project
    schedules=$(curl --request GET \
         --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
         "https://gitlab.ellisbs.co.uk/api/v4/projects/${project_id}/pipeline_schedules")
    
    # Play each schedule
    echo $schedules | jq -r '.[] | select(.id) | "\(.id) \(.description)"' | \
    while read schedule_id description; do
        echo "  Playing schedule: $description (ID: $schedule_id)"
        curl --request POST \
             --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
             "https://gitlab.ellisbs.co.uk/api/v4/projects/${project_id}/pipeline_schedules/${schedule_id}/play"
    done
done
```
## Accessing the GitLab Server
To get onto the GitLab server:

    kubectl exec -ti service/gitlab -n gitlab -- bash

Then run the `GitLab Rails console`:

    gitlab-rails console

## Creating a New Root User
If a root user is missing, you can create one.

### Create a new namespace (if needed):

    root_group = Namespace.create(name: 'root_group', path: 'root_group')

### Create a new root user:

    root_user = User.new(
      username: 'root',
      email: 'root@example.com',
      password: 'password',
      password_confirmation: 'password',
      name: 'Root User',
      admin: true,
      namespace: root_group
    )
    root_user.save!

Note: The password password will not be accepted. Make it more difficult!

## Application Settings

To access application settings:

    app_setting = ApplicationSetting.current

## Projects

### To list all projects:

    curl --request GET \
         --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
         "https://gitlab.ellisbs.co.uk/api/v4/projects" | jq ".[].name"

The jq ".[].name" returns just the repo names.

### Project Schedules

#### List a particular project's schedules:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects/6/pipeline_schedules" | jq .

#### List all pipeline schedules:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects" |
	     jq ".[].id" | xargs -I{} curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects/{}/pipeline_schedules" | jq "."

#### To get an individual pipeline schedule:

	GET /projects/:id/pipeline_schedules/:pipeline_schedule_id

Just add the schedule ID to the end of the route.

#### List all pipelines for a particular schedule:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects/6/pipeline_schedules/5/pipelines" | jq "."

#### Create a new pipeline schedule for a project:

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

#### Run all schedules for all projects:

A bash script that loops through all the projects, locates all the schedules with description "Build packages", and runs them:

    #!/usr/bin/env bash
	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/projects" 2>/dev/null | \
	jq -r '.[] | select(.id) | "\(.id) \(.name)"' | \
	while read project_id project_name; do
	    # Get the schedule ID for the "daily" schedule in this project
	    schedule_id=$(curl --request GET \
	         --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	         "https://gitlab.ellisbs.co.uk/api/v4/projects/${project_id}/pipeline_schedules" 2>/dev/null| \
	    jq -r '.[] | select(.description=="Build packages") | .id')
	    
	    echo "Project_name: $project_name Project_id: $project_id Schedule_id: $schedule_id"
	    if [ ! -z "$schedule_id" ]; then
	        echo "Triggering schedule for $project_name (ID: $project_id)"
	        # Trigger the pipeline schedule
	        curl --request POST \
	             --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	             "https://gitlab.ellisbs.co.uk/api/v4/projects/${project_id}/pipeline_schedules/${schedule_id}/play"
	    fi
	done

## Users

### List the users:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/users" | jq .

## Groups

### List the groups:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/groups" | jq "."

The jq "." makes it pretty. Add "?search=group-name" to find a group by name.

## GitLab Metrics from Prometheus

### Get the list of GitLab metrics:

	curl -s 'http://192.168.0.124:9090/api/v1/label/__name__/values' | 
	     jq -r '.data[]' | grep '^gitlab_'

## Runners
### List all runners:

	curl --request GET \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/runners/all" | jq .

Attributes:

	GET /runners/all?scope=online
	GET /runners/all?type=project_type
	GET /runners/all?status=online
	GET /runners/all?paused=true
	GET /runners/all?tag_list=tag1,tag2

### Create a runner for a user:

	curl --request POST \
	     --header "PRIVATE-TOKEN: $SELF_GITLAB_TOKEN" \
	     "https://gitlab.ellisbs.co.uk/api/v4/user/runners?runner_type=instance_type&run_untagged=true&description=untagged"

It returns JSON like this:

	{
	  "id": 16,
	  "token": "glrt-xxxxxxxxxxxxxxxxxxxx",
	  "token_expires_at": null
	}

The tag_list argument is a comma-separated list.

### Run All Scheduled Jobs
This script finds all the scheduled jobs on a GitLab instance and plays them.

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

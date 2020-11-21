# Input sources
* Django - https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django.html
* Migrations - https://stackoverflow.com/questions/62442212/aws-elastic-beanstalk-container-commands-failing
* DB
  * https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-rds.html
  * https://www.starwindsoftware.com/blog/deploying-django-project-to-aws-elastic-beanstalk-part-2-database-settings-configuration
* SSL configuration - https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/configuring-https.html

# How to deploy Django to AWS using Elastic Beanstalk

**Install AWS CLI**

`pip install awsebcli`


**ASW Deployment**

`mkdir .ebextensions`

Create .ebextensions\django.config with content

```
container_commands:
    01_sh_executable:
        command: find .platform/hooks/ -type f -iname "*.sh" -exec chmod +x {} \;
option_settings:
    aws:elasticbeanstalk:application:environment:
        DJANGO_SETTINGS_MODULE: ebdjango.settings
    aws:elasticbeanstalk:environment:proxy:staticfiles:
        /static: static
        /static_files: static_files
    aws:elasticbeanstalk:container:python:
        WSGIPath: ebdjango.wsgi:application
```
**Run the commands**
```
eb init -p python-3.7 kicoma
eb init
eb create kicoma-env
eb status
```

Create .platform/hooks/predeploy/01_migrations.sh with a content
```
container_commands:
    01_sh_executable:
        command: find .platform/hooks/ -type f -iname "*.sh" -exec chmod +x {} \;
option_settings:
    aws:elasticbeanstalk:application:environment:
        DJANGO_SETTINGS_MODULE: ebdjango.settings
    aws:elasticbeanstalk:environment:proxy:staticfiles:
        /static: static
        /static_files: static_files
    aws:elasticbeanstalk:container:python:
        WSGIPath: ebdjango.wsgi:application
```

## Add a DB
Update settings file
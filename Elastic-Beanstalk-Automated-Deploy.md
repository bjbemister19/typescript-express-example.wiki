Example deployment workflow for elastic beanstalk. Create a workflow called deploy.yml, and write the action to look like the following. 
To deploy
 - Create a tag eg, v1, v2, etc

Caveats
 - Version label is currently hardcoded in the deploy workflow, and will need to be updated manually, this is not ideal, and I will look into fixing later

```
name: Deploy
on:
  push:
    tags:
      - 'v[0-9]+'

jobs:
  build:
    runs-on: ubuntu-latest
    environment: deploy
    steps:

    - name: Checkout source code
      uses: actions/checkout@v2

    - name: Install Dependancies
      run: npm install
    
    - name: Build Project
      run: npm run build

    - name: Generate deployment package
      run: zip -r deploy.zip . -x '*.git*'

    - name: Deploy to EB
      uses: einaregilsson/beanstalk-deploy@v22
      with:
        aws_access_key: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws_secret_key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        application_name: YourApplicationName
        environment_name: YourApplicationName-env
        version_label: 2
        region: us-east-1
        deployment_package: deploy.zip
```
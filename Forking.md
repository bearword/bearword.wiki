This is how to copy this for your own [AWS](https://portal.aws.amazon.com/billing/signup) account. [Fork this repository](https://github.com/thejohnhoffer/bearword/fork). In your forked copy of this repository, click the "⚙ Settings" tab and change the repository name to whatever you like.

### Clone Repo

In a bash shell, run this to get `your_repo_name` from `your_github_account`:

```bash
WHAT=your_repo_name
WHERE=your_github_account
REPO="https://github.com/$WHERE/$WHAT"
git clone --recursive $REPO
cd $WHAT
```

### Python Setup

Follow [our guide](Python-Setup) to make a virtual environment using python3 and pip.

### AWS Setup

[Set up AWSCLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

- Add [new user](https://console.aws.amazon.com/iam/home#/users)
  - (Optional?) Add user to `AWSLambdaFullAccess`
  - (Optional?) Add user to `AdministratorAccess`
  - (Optional?) Add user to `AmazonDynamoDBFullAccess`

Configure local aws with new user Acess Keys:

```
aws configure
```

### Zappa Setup

```
zappa init
zappa deploy dev
```

- [DyanmoDB Full Access Policy](https://console.aws.amazon.com/iam/home#/policies/arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess$serviceLevelSummary?section=attached_entities)
  - attach policy to bewo-dev-ZappaLambdaExecutionRole
- On the [API Gateway dashboard](https://us-east-2.console.aws.amazon.com/apigateway/home) choose Resources, click Actions and choose Deploy API
- Redirect the 'dev' stage of this API to a [custom domain name](https://us-east-2.console.aws.amazon.com/apigateway/home?region=us-east-2#/custom-domain-names)
    - Add [ACM Certificate](https://us-east-2.console.aws.amazon.com/acm/home) for your domain
    - Download the verification CNAME record and manually apply it in your domain's DNS settings
    - Add CNAME record to domain matching the AWS API custom domain mapping
        - From custom domain name
        - To `Target Domain Name`

## Development

Check out the [readme](https://github.com/thejohnhoffer/bearword#development) for build instructions!
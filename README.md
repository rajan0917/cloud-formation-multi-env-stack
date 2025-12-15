# cloud-formation-multi-env-stack

aws cloudformation deploy \
  --template-file root.yaml \
  --stack-name dev-stack \
  --parameter-overrides Environment=dev \
  --capabilities CAPABILITY_NAMED_IAM

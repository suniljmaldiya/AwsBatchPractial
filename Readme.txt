
Section 5 Reference:
---------------------
Docker install:
-----------------
sudo yum update -y
sudo amazon-linux-extras install -y docker
sudo service docker start
sudo usermod -a -G docker ec2-user

Create directory:
------------------
mkdir hello_docker 
cd hello_docker


Dockerfile:
------------
FROM python:3.8
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
CMD ["python","app.py"]


vi app.py:
-----------
import requests
import boto3
import pytz
from datetime import datetime
import uuid

# Set your AWS credentials and region for DynamoDB
region_name = 'us-east-1'
ist = pytz.timezone('Asia/Kolkata')  # Indian Standard Time
current_time = datetime.now(ist).isoformat()
# Set your DynamoDB table name
table_name = 'bitcoin_price_storer'
# Set the REST API endpoint
api_url = 'https://api.coinbase.com/v2/prices/btc-usd/spot'

# Create a DynamoDB client
dynamodb = boto3.client('dynamodb',region_name=region_name)

# Function to create an item in DynamoDB table
def put_item_to_dynamodb(item):
    dynamodb.put_item(TableName=table_name, Item=item)

def main():
  # Fetch data from the REST API
  response = requests.get(api_url)
  data = response.json()

  data_to_ingest={"amount":{"S":data["data"]["amount"]},"base":{"S":data["data"]["base"]},"currency":{"S":data["data"]["currency"]},"timestamp":{"S":current_time},"uuid":{"S":str(uuid.uuid4())}}
  put_item_to_dynamodb(data_to_ingest)
  print(f'Item {data_to_ingest} added to DynamoDB table {table_name}.')

  print('Data transfer complete.')

main()

vi requirements.txt:
---------------------
requests
urllib3==1.26.6
boto3
pytz
uuid

Run Docker:
-------------
Converts your Dockerfile into an image: docker build -t welcome-app .

To view all the images: docker image ls

docker run  welcome-app

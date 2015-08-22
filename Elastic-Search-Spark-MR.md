1. 1. Create Index for testing Spark and MR API :

curl -X POST http://es-cluster.com/marketing/revenue/1 -d '
{
   "marketing": {
      "mappings": {
         "revenue": {
            "properties": {
               "customer": {
                  "type": "string"
               },
               "amount": {
                  "type": "string"
               },
               "closingtime": {
                  "type": "date_hour_minute_second",
                  "format": "dateOptionalTime",
                  "enabled" : true,
            	  "store" : true
               },
               "businesstype": {
                  "type": "string"
               }
            }
         }
      }
   }
}
'
2. Import data into Elastic Search using Hadoop Map-Reduce API
> JobDataImporterClient.java

sample data can also be added to ES as follows :
$ curl -XPUT 'http://es-cluster.com/marketing/revenue/1' -d '{
    "customer" : "ABC Corp",
    "amount" : "10000",
    "closingtime" : "5",
    "businesstype" : "software"
}'

$ curl -XPUT 'http://es-cluster.com/marketing/revenue/2' -d '{
    "customer" : "XYZ Corp",
    "amount" : "20000",
    "closingtime" : "15",
    "businesstype" : "hardware"
}'

3. Read data from Elastic Search using Hadoop Map-Reduce API
> HadoopJobDataReader.java

Note : specify a non-existent final target output folder : 
String[] params = new String[]{"marketing/revenue", "output/a2" };

Result : following is sample transaction output of MR

(ABC Corp,10000)
(XYZ Corp,20000)

		
4. Read data from Elastic Search using SPARK API (in memory computation)
> SparkJobDataReader.java

Note : specify a non-existent final target output folder and es host 

Result : following is sample output of Spark

(ABC Corp,10000)
(XYZ Corp,20000)

If we import more data, we shall see that the count has increased once we run the Spark program.

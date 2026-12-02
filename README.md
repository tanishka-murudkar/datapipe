output_file = "DATAPIPE_out.xlsx"
 Api_Timeout_Sec = 10
source = [
         {
          "store": "Pune"
          "type": "csv"
          "path": "datapipe/pune.csv"
        }
        {
           "store": "Nagpur"
           "type": "csv"
           "path": "datapipe/nagpur.csv"
        }
        {
            "store": "Mumbai"
            "type": "api"
            "url": 
            "https://Tanishka Murudkar.com/api/datapipe/mumbai/sales"
        }
        {
            "store": "Nashik"
            "type": "api"
            "url": 
           "https://Tanishka Murudkar.com/api/datapipe/nashik/sales"
        ]
            

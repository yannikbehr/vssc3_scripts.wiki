# VS(SC3) scripts

Scripts to analyse the performance of VS(SC3). To run them you will need the following 
additional Python packages installed:

psycopg2  
pscycopg2.extras  
MySQLdb  
obspy  
numpy  
matplotlib  

The '-h' option will give you help on the command line options. 

## Examples

To measure data latencies run the following command (note this depends on scqc running):

    data_latency.py 

To get the distribution of pick delays run the following command:

    sc3vs_pick_delays.py --host your.database.host -u username -p password --port yourdbport -d yourdbname --dbtype mysql --networks 'CH,MN,GU' --new -o data-output-file.txt --plotfile=data-plot.png

And to get the distribution of origin creation times run the following:
    
    vssc3_origin_creation_time.py --host your.database.host -u username -p password --port yourdbport -d yourdbname --dbtype mysql --new -o data-output-file.npz --plotfile=data-plot.png

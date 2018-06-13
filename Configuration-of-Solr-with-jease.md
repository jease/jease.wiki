For use Solr in your project, please check this step:

1)Download last version of solr from [http://lucene.apache.org/solr/downloads.html](http://lucene.apache.org/solr/downloads.html)

2)Download jease core for solr from [https://github.com/jease/solr-core/archive/jease.zip](https://github.com/jease/solr-core/archive/jease.zip)

3)Copy above file to <SOLR_HOME>/

4)Start Solr from command line

5)Now you can use your solr address in JEASE\_SOLR\_URL

> http://localhost:8983/solr/jease

For copy current data from Object Database (DB4O,PERST,ZOODB) you can use this command to copy it.

java -cp target/ROOT/WEB-INF/classes:target/ROOT/WEB-INF/lib/* jfix.db4o.engine.migration.AnytoSolr http://localhost:8983/solr/jease  
 

Please notice that if you start using jease and want to use Solr, no need to above command, because all data and new page store in Object database and store in Solr simultaneously. so be happy...
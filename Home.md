# Test applications
* [Source code](https://github.com/gapran/db_utils/tree/master/test_applications)
* Index:
  * [WebGoat v.8.0.0 M23](https://github.com/WebGoat/WebGoat/archive/v8.0.0.M23.zip) (Java)
  * [Bricks v.2.2 Tuivai](https://sourceforge.net/projects/owaspbricks/files/Tuivai%20-%202.2/OWASP%20Bricks%20-%20Tuivai.zip/download) (PHP)
  * [DaCapo benchmarks Bach](https://sourceforge.net/projects/dacapobench/files/latest/download) (Java .jar)

# Test tools
* [Checkmarx v.8.8.0](https://www.checkmarx.com/)
* [FindBugs v 3.0.1](http://findbugs.sourceforge.net/) 
* [checkstyle 8.18](http://checkstyle.sourceforge.net/) 

# Analysis results interpreters
  * [Source code](https://github.com/gapran/db_utils/tree/master/FormatTranslator)
    * Checkmarx CSV to SARIF
    * FindBugs XML to SARIF
    * checkstyle XML to SARIF
  * Run instructions: 
    * XML to SARIF :
      * Run as maven project and add all the dependencies as mentioned in the POM.xml file.
      * The SARIF files for Findbugs, CheckStyle and Checkmarx would be stored inside the target folder.

# Scan results
* In raw and SARIF formats: [https://github.com/gapran/db_utils/tree/master/scan_results](https://github.com/gapran/db_utils/tree/master/scan_results)

# Database format
* Database Format Files : [https://github.com/gapran/db_utils/tree/develop/db]

# Misc
* [Examples of SARIF files](https://github.com/sarif-standard/sarif-spec-v1/blob/bdbec2a3a8917b91a5b851e3eb99a80ac9932240/document/AnnexG-Examples.mdk)
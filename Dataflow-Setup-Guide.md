This guide is for installing and configuring Apache Beam and Dataflow and will be used for Milestones 7 and 8. 

From your GCP console:

**1. enable the Dataflow API** (APIs & Services -> Dataflow -> Enable Dataflow API) 

**2. create new service account** (IAM & admin -> Service accounts -> Create Service Account)
   * service account name: robot
   * role: Project -> Owner
   * check off furnish a private key with key type = JSON
   * download `robot.json` to your local machine

**3. create a Cloud Storage bucket** (Storage -> Browser -> Create Bucket)
   * bucket name: `df-<group name>-<some unique suffix>` (Note: bucket names must be unique across all regions)
   * create these 3 folders in your bucket: staging, temp, output
 
**4. open Cloud Shell from the top-right-menu** (menu option called Active Google Cloud Shell) 
   * upload robot.json to your home directory
   * in your home directory, create a new file named config with the following 3 lines:<br/>
     `PROJECT=<project id>`<br/>
     `BUCKET=gs://<bucket name>`<br/>
     `GOOGLE_APPLICATION_CREDENTIALS=<home directory>/robot.json`<br/>

     Note:<br/>
     `<project id>` = the ID of your Google Cloud project<br/>
     `<bucket name>` = the name of your bucket<br/>
   * save and close the file<br/>
   * run: `source config` on the shell<br/>
   * in your home directory, create another file named .bash_profile with the following line:<br/>
     `source config`<br/>
   * save and close the file<br/>

**5. install the apache beam and dataflow libraries**
   * run: `pip install --user google-cloud-dataflow`

**6. test your Dataflow setup by running the Wordcount example**
   * first, run wordcount on Cloud Shell VM: `python -m apache_beam.examples.wordcount --output wordcount.out`
   * if you see any errors in stdout, stop and debug. 
   * open wordcount.out and look at the contents. You should see a list of words along with their frequency. 
   * second, run wordcount on Dataflow:<br/>
    `python -m apache_beam.examples.wordcount \`<br/>
     `--project $PROJECT \`<br/>
     `--runner DataflowRunner \`<br/>
     `--staging_location $BUCKET/staging \`<br/>
     `--temp_location $BUCKET/temp \`<br/>
     `--output $BUCKET/results/output`<br/> 
   * open your Dataflow console, find the job, and examine the output in the output folder of your storage bucket.
   * if the wordcount job ran successfully, your Dataflow setup is complete. 

**Very important:** you'll need to re-run `pip install --user google-cloud-dataflow` on each new Cloud Shell instance. The VM is ephemeral, the only thing that persists across sessions is your home directory. 
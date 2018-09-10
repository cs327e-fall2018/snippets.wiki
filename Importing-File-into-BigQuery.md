1. In the main menu on the GCP Console, scroll down to **BigQuery**.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_1.PNG)

2. Once the GCP console opens, click on your project in the left menu under **Resources**.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_2.PNG)

3. Then click on the **Create Dataset** option in the bottom half of the screen.
4. Enter the name of your dataset.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_3.PNG)

5. Once your dataset is created, click on your dataset under your project in the **Resources** menu.
6. Click on **Create Table** once the context menu for your dataset is displayed.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_4.PNG)

7. Change the **Create table from:** option to **Google Cloud Storage**. Then browse the file from the GCS bucket by clicking on **browse** and select file. Change the **File format** to CSV.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_5.PNG)


![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_6.PNG)

8. Enter the name of your table under **Destination table**. 
9. Under **Schema**, tick the **Schema and input parameter** under **Auto detect** and click on **Create table**.
10. You can check the progress of your load job by click on the the **Job History** option in the left menu.
11. If your load job was successfully completed, a green checked circle will appear next to the job. If not, the a red exclamation will appear next to the job. You can see the error in your job by clicking on the job and then troubleshoot it.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_9.PNG)

12. If your load job was successful, the table will appear under you dataset. To preview the contents of the table, you can click on the table and select the **Preview** option in the contextual menu.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_7.PNG)

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/BQ_8.PNG)
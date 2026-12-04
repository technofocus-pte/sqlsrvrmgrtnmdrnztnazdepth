# Lab 8: Configure Cross-Region Disaster Recovery with Failover Groups

### Lab overview

Fabrikam Retail’s OrdersDB takes orders from the web storefront around the clock. The business has set these disaster recovery targets for a regional outage:
- **RPO:** lose no more than a few seconds of orders.
- **RTO:** be taking orders again within 1 hour.
- **No application changes after a failover:** the storefront must keep using the same connection string.
- **Cost:** the standby copy exists only for disaster recovery, so Fabrikam doesn’t want to pay SQL Server licensing for it. Fabrikam also has SQL Server Standard core licenses with Software Assurance that it can bring to Azure.


You build and rehearse the DR configuration before go-live.

### Objectives

After completing this lab, you will be able to:
- Create a failover group that replicates a database to a second region.
- Designate the secondary database as a license-free standby replica.
- Use the failover group’s listener endpoint so that applications don’t change after a failover.
- Perform and time a planned failover and a failback, and confirm that no data was lost.
- Apply Azure Hybrid Benefit and explain how both licensing benefits change the cost of a DR pair.


### Getting Started: Deploy the Primary Database and the Secondary Server

### Task 1: Create OrdersDB on the primary server

1. In the portal search bar, type `SQL databases`. Under **Services**, select **Azure SQL Database**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image1.png)

1. Click **+ Create**. If a menu opens, select **SQL database**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image2.png)

1. On the **Basics** tab, set **Resource group** to **ResourceGroup1** and **Database name** to `OrdersDB`. Under **Server**, click **Create new**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image3.png)

1. In the **Create SQL Database Server** pane, set **Server name** to `sql-fabrikam-pri-@lab.labinstance.id`, **Location** to **Central US**, **Authentication method** to **Use SQL authentication**, **Server admin login** to `sqladminuser`, and **Password** and **Confirm password** to +++Fabrikam!Lab2026+++. Click **OK**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image4.png)

1. Set **Want to use SQL elastic pool?** to **No** and **Workload environment** to **Development**.

1. Under **Compute + storage**, click **Configure database**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image5.png)

1. Set **Service tier** to **General Purpose**, **Compute tier** to **Provisioned**, **Hardware configuration** to **Standard-series (Gen5)** and **vCores** to **2**. Set **Would you like to make this database zone redundant?** to **No**. Click **Apply**.

    **Why provisioned, not serverless?** The license-free standby replica and Azure Hybrid Benefit, both used in this lab, apply only to the provisioned compute tier.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image6.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image7.png)

1. Under **Backup storage redundancy**, select **Locally-redundant backup storage**. The failover group, not the backups, protects this database against a regional outage.

    Click **Next: Networking**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image8.png)

1. Set **Connectivity method** to **Public endpoint**, **Allow Azure services and resources to access this server** to **No**, and **Add current client IP address** to **Yes**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image9.png)

1. Click the **Additional settings** tab. Set **Use existing data** to **Sample** and click **OK** in the confirmation dialog.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image10.png)

1. Click **Review + create**, then **Create**. Don’t wait; go straight to Task 2.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image11.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image12.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image13.png)


### Task 2: Create the secondary server

1. In the portal search bar, type `SQL servers`, select **SQL servers** under **Services**, and under Azure SQL Database create a **SQL Logical Server**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image14.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image15.png)

1. On the **Basics** tab, set:

    - **Resource group:** @lab.CloudResourceGroup(ResourceGroup1).Name
    - **Server name:** `sql-fabrikam-dr-@lab.labinstance.id`
    - **Location:** **East US**
    - **Authentication method:** Use SQL authentication
    - **Server admin login:** `sqladminuser`
    - **Password** and **Confirm password:** `Fabrikam!Lab2026`

    >[!Alert] Double check the location is set to **East US** or any other available Region that is NOT @lab.CloudResourceGroup(ResourceGroup1).Location.
    
    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image16.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image17.png)


1. Click **Next: Networking**. Set **Allow Azure services and resources to access this server** to **No**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image18.png)

1. Click **Review + create**, then **Create**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image19.png)

    Once the deployment completes, navigate to **Home**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image20.png)

    **Expected result:** both deployments complete within 5 minutes. The secondary server holds no database yet; the failover group creates it.

    **Why add your IP to the secondary server too?** Server firewall rules aren’t copied by a failover group. If they exist only on the primary server, clients are locked out after a failover.


## Exercise 1: Create a Failover Group with a License-Free Standby Replica

A failover group replicates one or more databases to a server in another region and gives them two listener endpoints that always point at the current primary and secondary. You add OrdersDB and mark its secondary as a standby replica, used only for DR.

### Task 1: Create the failover group

1. Open the primary server **sql-fabrikam-pri-@lab.labinstance.id**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image21.png)

1. In the left menu, click **Data management > Failover groups**, then click **+ Add group**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image22.png)

1. Set:

    - **Failover group name:** `fog-fabrikam-@lab.labinstance.id`
    - **Server:** select **sql-fabrikam-dr-@lab.labinstance.id** (East US)
    - A blue banner at the top of the pane says **Failover policy has been set to the recommended value of Customer managed**. There is no field to change; the portal sets it for you.

    **Why customer managed?** With this policy, Fabrikam decides when to fail over. Microsoft-managed failover waits for Microsoft to declare a regional outage, which can take longer than Fabrikam’s 1-hour RTO.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image23.png)


1. Under **Databases within the group**, click **Configure database**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image24.png)

1. Select **OrdersDB**.

    If the pane offers a **Standby replica** option for OrdersDB, select it and select the check box confirming that you’ll use the secondary only for standby. If it isn’t offered here, you set it in Task 3.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image25.png)

1. Click **Create**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image26.png)

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image27.png)

    **Expected result:** the failover group is created within a minute, and initial seeding copies OrdersDB to East US. For this small database, seeding takes 2 to 5 minutes.


### Task 2: Check the replication and the listeners

1. Open the primary server **sql-fabrikam-pri-@lab.labinstance.id** (if you left it, type `SQL servers` in the portal search bar, select **SQL servers** under **Services**, and click the server). In the server’s left menu, click **Data management > Failover groups**, then click **fog-fabrikam-@lab.labinstance.id**. If it isn’t listed yet, click **Refresh**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image28.png)

1. Click the **Databases within group** tab.

    **Expected result:** under **Primary server: sql-fabrikam-pri-@lab.labinstance.id** (Central US), **OrdersDB** shows **Online**. Under **Secondary server: sql-fabrikam-dr-@lab.labinstance.id** (East US), **OrdersDB** shows **Non-readable**. Non-readable means seeding has finished and the secondary is a standby replica, which can’t serve reads. If the secondary still shows seeding, click **Refresh** every minute until it changes.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image29.png)

1. Click the **Configuration details** tab and find the two listener endpoints:

    - **Read/write listener endpoint:** fog-fabrikam-@lab.labinstance.id.database.windows.net
    - **Read-only listener endpoint:** fog-fabrikam-@lab.labinstance.id.secondary.database.windows.net

    **Why the listener matters:** the storefront connects to **fog-fabrikam-@lab.labinstance.id.database.windows.net**, never to a server name. After a failover, Azure points the listener at the new primary, so the connection string doesn’t change.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image30.png)


### Task 3: Confirm the standby replica

1. Open the secondary server **sql-fabrikam-dr-@lab.labinstance.id** and, in the left menu, click **Settings > SQL databases**.

    Click **OrdersDB**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image31.png)

1. On the **Overview** page, check **Replica type** in the **Essentials** section.

    **Expected result:** **Replica type** is **Standby**. Azure doesn’t charge SQL Server licensing for a standby replica’s vCores. You still pay for its compute and storage.

    **If Replica type shows Geo instead,** the failover group pane didn’t set it. On the secondary OrdersDB, click **Data management > Replicas**, find OrdersDB, select the ellipsis (**…**) and choose the option to convert it to a standby replica. Confirm the standby check box and click **Yes**. Refresh the **Overview** page.

    **What standby means:** a standby replica is for disaster recovery only. It can’t serve read queries, so the read-only listener isn’t available for reporting while the secondary is standby. If Fabrikam later wants to offload reads to East US, the secondary must become a normal geo-replica and pay for its license.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image32.png)


## Exercise 2: Rehearse a Planned Failover

You save an order, fail the group over to East US, and confirm that the order is there and that the listener now points at East US.

### Task 1: Write an order and check where the listener points

1. Click the search bar at the top of the portal and type `SQL databases`.

1. Under **Services**, click **Azure SQL Database**.

1. The list shows two rows called **OrdersDB**. Look at the **Server** column and click the **OrdersDB** whose server is **sql-fabrikam-pri-@lab.labinstance.id**, with **Location** **Central US**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image33.png)

1. The OrdersDB **Overview** page opens. In **Essentials**, check that **Server name** shows **sql-fabrikam-pri-@lab.labinstance.id.database.windows.net**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image34.png)

1. In the left menu, click **Query editor**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image35.png)

1. Sign in with `sqladminuser` and `Fabrikam!Lab2026` and click **Connect**.

1. Run:

    **T-SQL (on the primary OrdersDB)**

    ```
    CREATE TABLE dbo.DrDrill (Step nvarchar(50) PRIMARY KEY, StepTimeUtc datetime2(0) NOT NULL DEFAULT SYSUTCDATETIME());
    INSERT dbo.DrDrill (Step) VALUES (N'Order saved before failover');
    SELECT Step, StepTimeUtc FROM dbo.DrDrill;
    ```

    **Expected result:** one row.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image36.png)

1. On the portal toolbar, click the **Cloud Shell** icon (**>_**) and choose **Bash**. If this is your first time, select **No storage account required**, choose your subscription and click **Apply**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image37.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image38.png)

1. Run this:

    **Bash**

    `nslookup fog-fabrikam-@lab.labinstance.id.database.windows.net`

    **Expected result:** the **Aliases** section includes **sql-fabrikam-pri-@lab.labinstance.id.database.windows.net**. The read/write listener points at the Central US server. Leave Cloud Shell open.

    ![A screenshot of a computer screen Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image39.png)

    **Close** the Cloud Shell.


### Task 2: Fail over to East US

1. Return to **sql-fabrikam-pri-@lab.labinstance.id > Data management > Failover groups > fog-fabrikam-@lab.labinstance.id**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image40.png)

1. Stay on the **Configuration details** tab.

1. Scroll right along the **sql-fabrikam-dr-@lab.labinstance.id** (**East US**) row, the **Secondary** row.

1. If there’s an ellipsis (**…**) at the end of that row, click it and select **Failover** (not **Forced failover**).

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image41.png)

1. Read the warning and click **Yes**. Note the time.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image42.png)

    **Failover vs. forced failover:** a planned **Failover** first synchronizes the secondary, so no data is lost; you use it for drills and planned moves. **Forced failover** switches roles immediately without waiting for the secondary to catch up, so recent transactions can be lost. You use it only when the primary region is down and waiting would break the RTO.

1. Click **Refresh** until the roles swap.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image43.png)

    **Expected result:** within 1 to 2 minutes, **sql-fabrikam-dr-@lab.labinstance.id** in East US is **Primary** and **sql-fabrikam-pri-@lab.labinstance.id** in Central US is **Secondary**.


### Task 3: Confirm no data loss and the new listener target

1. In Cloud Shell, run the same command again:

    **Bash**

    `nslookup fog-fabrikam-@lab.labinstance.id.database.windows.net`

    **Expected result:** the **Aliases** section now includes **sql-fabrikam-dr-@lab.labinstance.id.database.windows.net**. The listener moved to East US, with no change to the name applications use. If it still shows the old server, wait a minute and run it again; DNS records can take up to a minute to update.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image44.png)

1. In the portal search bar, type `SQL databases`.

1. Under **Services**, click **Azure SQL Database**.

1. In the list, click the **OrdersDB** whose **Server** column shows **sql-fabrikam-dr-@lab.labinstance.id**, with **Location** **East US**.

    ![](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image45.png)

1. In the left menu, click **Query editor**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image46.png)

1. Sign in with `sqladminuser` and `Fabrikam!Lab2026`. If you see a firewall error, click **Allowlist IP**, then **OK**. Run:

    **T-SQL (on the new primary OrdersDB, East US)**

    ```
    INSERT dbo.DrDrill (Step) VALUES (N'Order saved after failover');
    SELECT Step, StepTimeUtc FROM dbo.DrDrill ORDER BY StepTimeUtc;
    ```

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image47.png)

    **Expected result:** two rows. **Order saved before failover** made it across, so the planned failover lost no data (RPO zero), and the database in East US accepts new orders.

    **What you measured:** the time from clicking **Failover** to the roles swapping is your failover time, about 1 to 2 minutes, well inside the 1-hour RTO. In a real outage, add the time it takes Fabrikam to decide to fail over; that decision is usually the largest part of the RTO.


## Exercise 3: Fail Back and Optimize the Cost of the DR Pair

After the drill, you return OrdersDB to Central US, where the storefront normally runs. Then you apply Fabrikam’s spare licenses to the primary.

### Task 1: Fail back to Central US

1. Open **sql-fabrikam-dr-@lab.labinstance.id** (now the primary). In the left menu, click **Data management > Failover groups** and click **fog-fabrikam-@lab.labinstance.id**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image48.png)

1. On the toolbar, click **Failover** and click **Yes**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image49.png)

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image50.png)

1. Click **Refresh** until the roles swap back.

    **Expected result:** **sql-fabrikam-pri-@lab.labinstance.id** in Central US is **Primary** again, and **sql-fabrikam-dr-@lab.labinstance.id** is **Secondary**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image51.png)

1. Open **sql-fabrikam-dr-@lab.labinstance.id > OrdersDB** (the secondary again) and check **Replica type** on the **Overview** page.

    **Expected result:** **Standby**, so the license-free benefit applies again now that this database is the secondary.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image52.png)


### Task 2: Apply Azure Hybrid Benefit to the primary

1. Open **sql-fabrikam-pri-@lab.labinstance.id > OrdersDB** (the primary). In the left menu, click **Settings > Compute + storage**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image53.png)

1. Under **Save money** (or **License type**), select **Yes** for **Already have a SQL Server License?** and select the check box confirming that you have SQL Server licenses with Software Assurance. Leave every other setting unchanged and click **Apply**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image54.png)

    **Expected result:** a notification confirms the update, and the cost summary on the page drops, because the SQL license part of the price is removed.

    **Licensing rule:** 2 vCores of General Purpose use 2 SQL Server Standard core licenses with Software Assurance, which Fabrikam has spare. The standby secondary needs no licenses at all.


### Task 3: Review the cost of the DR pair

1. On the same **Compute + storage** page, look at the **Cost summary** and note the **Estimated cost/month** and the **Azure Hybrid Benefit discount** line.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image55.png)

1. Open the secondary, **sql-fabrikam-dr-@lab.labinstance.id > OrdersDB**, click **Settings > Compute + storage**, and look at its **Cost summary**.

    ![A screenshot of a computer Description automatically generated](https://raw.githubusercontent.com/technofocus-pte/sqlsrvrmgrtnmdrnztnazdepth/refs/heads/main/Lab%20Guides/Lab%208/media/image56.png)

    **Expected result:** both databases show compute and storage costs, but neither includes a SQL license charge: the primary because of Azure Hybrid Benefit, the secondary because it is a standby replica.


## Conclusion

In this lab, you built cross-region disaster recovery for Fabrikam’s OrdersDB. You created a failover group from Central US to East US and gave applications a listener endpoint that never changes. You rehearsed a planned failover and a failback, measured a failover time of minutes against a 1-hour RTO, and confirmed that no orders were lost. Finally, you cut the cost of the DR pair by making the secondary a license-free standby replica and applying Azure Hybrid Benefit to the primary, and reviewed when each benefit applies.

### Clean Up Resources

A failover group must be deleted before its servers, so work in this order. Keep **ResourceGroup1**.

1. **Delete the failover group:** open **sql-fabrikam-pri-@lab.labinstance.id > Data management > Failover groups**, click **fog-fabrikam-@lab.labinstance.id**, click **Delete** on the toolbar, and click **Yes**.

    **Expected result:** the group is removed. Both copies of OrdersDB still exist, now as separate databases.

1. **Delete the secondary server:** open **sql-fabrikam-dr-@lab.labinstance.id**, click **Delete** on the toolbar, type `sql-fabrikam-dr-@lab.labinstance.id` and click **Delete**. This also deletes its copy of OrdersDB.

1. **Delete the primary server:** open **sql-fabrikam-pri-@lab.labinstance.id**, click **Delete**, type `sql-fabrikam-pri-@lab.labinstance.id` and click **Delete**.

1. In the portal search bar, type `All resources` and select **All resources**. Set the **Resource group** filter to **ResourceGroup1** and click **Refresh**.

    **Expected result:** none of the Lab 8 resources is listed, and **ResourceGroup1** still exists.

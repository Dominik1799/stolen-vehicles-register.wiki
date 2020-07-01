
# 2. Kontrolný bod
* `SELECT id, count, owner, brand, model, modelyear, vin`<br/>
`FROM (SELECT vehicleid, COUNT(*) FROM vehicle_history GROUP BY vehicleid ORDER BY COUNT DESC LIMIT 16)`<br/>
`AS topvehicles `<br/>
`INNER JOIN vehicles ON vehicles.id = topvehicles.vehicleid;`
<br/>Toto query vráti zoznam najkradnutejších vozidiel v našej databáze.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/top_vehicles.png)

* `SELECT firstname,lastname,vehicleCount `<br/>
`FROM owners `<br/>
`INNER JOIN (SELECT owner,count(*) AS vehicleCount FROM vehicles GROUP BY owner) table2 on `<br/>
`table2.owner=id `<br/>
`where vehicleCount > 1 `<br/>
`ORDER BY vehicleCount desc`<br/>
<br/>Toto query vráti zoznam majiteľov áut, ktorí vlastnia viac ako 1 kradnute auto.
![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/top_owners.png)

# 3. Kontrolny bod
* `SELECT groupname, criminalamount, demand.averageAge`<br/>
`FROM (SELECT DISTINCT `<br/>
`	  		criminal.criminalgroup, groupname `<br/>
`			COUNT(*) OVER (PARTITION BY criminal.criminalgroup) AS CriminalAmount,`<br/>
`			EXTRACT(YEAR FROM (AVG(AGE(now(),birthdate)) over (PARTITION BY criminal.criminalgroup))) AS averageAge `<br/>
`	FROM criminal`<br/>
`	INNER JOIN criminalgroup`<br/>
`	ON criminal.criminalgroup = criminalgroup.id) AS demand`<br/>
`WHERE demand.criminalgroup > 0 AND`<br/>
`UPPER(groupname) LIKE UPPER('%name%')`<br/>
`and demand.averageage > age`<br/>
`ORDER BY averageage DESC `<br/>

<br/> Tento query pomocou window functions vytvori tabulku, z ktorej vieme zistit pocet 
kriminalnikov v skupine a ich priemerny vek na skupinu. 

![](https://github.com/FIIT-DBS2020/project-horvath_drobny/blob/master/diagrams/searchingGroupsByAge.JPG)
---
date created: Monday, October 12th 2026, 12:29:09 pm
date modified: Monday, November 23rd 2026, 5:17:12 pm
---

# To Be Written
- [[Consumption]]
- [[Fungal Folk]]
- [[You're Only an Hour Away from Atlanta Georgia]]
- [[Eugene Eocene the Librarian Giant Snail]]
- [[Megaloi Archontes]]
- [[Twelve Knights of Jupiter]]
- [[University City]]
- [[Various Bats]]
- [[Continental Moose]]
- [[Green Men]]
- [[Grey Men]]
- The [[Kita no Shuugekisha: Viking Samurai]]
- The [[Lutrinae Escheat]]
- [[Nipo-Brasileiros]]
- 




# Data

```dataviewjs
const dates = []
const labels = [];
const data_m = [];
const data_c = [];
const current_date = new Date();


for(let i = -6; i <= 0; i++) { 
	var new_date = new Date();
	new_date.setDate(new_date.getDate() + i);
	dates.push(new_date);
	labels.push(new_date.getDate());
}


for (let i = 0; i <= 6; i++) {
	var today = dates[i]
	var mm = today.getMonth() + 1
	var dd = today.getDate()
	
	if (mm < 10){
	mm = String("0"+mm)
	}
	if (dd < 10){
	dd = String('0' + dd)
	}

	const yy = today.getFullYear()
	
	const today_date = String(yy + '-' + mm + '-' + dd)
	
	
	var count = dv.pages().where(t => t.file.mday.ts == dv.date(today_date)).length
	data_m.push(count)
}

for (let i = 0; i <= 6; i++) {
	var today = dates[i]
	var mm = today.getMonth() + 1
	var dd = today.getDate()
	
	if (mm < 10){
	mm = String("0"+mm)
	}
	if (dd < 10){
	dd = String('0' + dd)
	}

	const yy = today.getFullYear()
	
	const today_date = String(yy + '-' + mm + '-' + dd)
	
	
	
	var count = dv.pages().where(t => t.file.cday.ts == dv.date(today_date)).length
	data_c.push(count)}



const chartData = {  
    type: 'line',
    data: {
        labels: labels,
        datasets: [
        {
			label: 'Modified',
			borderColor: "#55bae7",
			backgroundColor: "#55bae7",
			pointBackgroundColor: "#55bae7",
			pointBorderColor: "#55bae7",
			pointHoverBackgroundColor: "#55bae7",
			pointHoverBorderColor: "#55bae7",
			data: data_m
        }, 
        {
			label: 'Created',
			borderColor: "#DC143C",
			backgroundColor: "#DC143C",
			pointBackgroundColor: "#DC143C",
			pointBorderColor: "#DC143C",
			pointHoverBackgroundColor: "#DC143C",
			pointHoverBorderColor: "#DC143C",
			data: data_c,
        }]
    }
};

window.renderChart(chartData, this.container);

```

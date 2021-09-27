```
CalculateAmount() {
	var selectedDate = this.selectedDate;
	var currentDate = new Date(this.currentDate);
	var endDateDifferenceDays = this.GetBusinessDatesCount(currentDate, selectedDate);
	return Calculation(endDateDifferenceDays);
}

GetBusinessDatesCount(startDate, endDate) {
	let count = 0;
	var curDate = new Date(startDate.getTime());
	while (curDate < endDate) {
		const dayOfWeek = curDate.getDay();
		if (dayOfWeek != saturday && dayOfWeek != sunday) count++;
		curDate.setDate(curDate.getDate() + 1);
	}
	return count;
}
```
<script lang="ts">
	import { Flexmonster } from "svelte-flexmonster";
	import "flexmonster/flexmonster.css";
	import "./styles.css";

	function customizeCell(cell: any, data: any) {
		if (data.type !== "value")
			return;

		if (!data.measure || data.measure.uniqueName !== "Ladder score") return;

		const score = data.value;

		let emoji = "";

		if (score >= 7) {
			emoji = "😃";
		} else if (score >= 5) {
			emoji = "😊";
		} else if (score >= 4) {
			emoji = "😐";
		} else {
			emoji = "😢";
		}

		cell.text = cell.text + emoji;
	}
</script>

<div class="fm-container">
	<h2 class="table-title"> Global Happiness Scores</h2>
	<Flexmonster
		toolbar={true}
		licenseFilePath="https://cdn.flexmonster.com/jsfiddle.charts.key"
		report={{
			dataSource: {
				type: "csv",
				filename: "/World-happiness-report-2024.csv"
			},
			slice: {
				rows: [
					{ uniqueName: "Regional indicator" },
					{ uniqueName: "Country name", sorting: "CountrySorting" }
				],
				columns: [{ uniqueName: "[Measures]" }],
				measures: [
					{ uniqueName: "Ladder score", aggregation: "average"},
					{ uniqueName: "Log GDP per capita", aggregation: "average"},
					{ uniqueName: "Social support", aggregation: "average"},
					{ uniqueName: "Healthy life expectancy", aggregation: "average"}
				],
				sorting: {
					column: {
						type: "desc",
						tuple: [],
						measure: {
							uniqueName: "Ladder score",
							aggregation: "average"
						}
					}

				}
			},
	  	formats: [{ name: "", decimalPlaces: 3 }],
			options: {
				grid: {
					type: "classic",
					showGrandTotals: "off",
					showTotals: "off",
					grandTotalCaption: "off"

				}
			}
		}}
		customizeCell={customizeCell}
	/>
</div>

<div class="fm-container fm-charts-container">
	<Flexmonster
		toolbar={false}
		licenseFilePath="https://cdn.flexmonster.com/jsfiddle.charts.key"
		report={{
			dataSource: {
				type: "csv",
				filename: "/World-happiness-report-2024.csv"
			},
			slice: {
				rows: [{
					uniqueName: "Country name",
					sort: "desc",
					filter: {
						query: {
							top: 10,
							measure: "Ladder score"
						}
					}
				}],
				columns: [{ uniqueName: "[Measures]" }],
				measures: [
					{ uniqueName: "Ladder score", aggregation: "average", format: "averageNumber" }
				]
			},
			formats: [{ name: "averageNumber", decimalPlaces: 3 }],
			options: {
				viewType: "charts",
				chart: {
					type: "bar",
					showDataLabels: true,
				}
			}
		}}
	/>
</div>

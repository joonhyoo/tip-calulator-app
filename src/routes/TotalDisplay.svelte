<script>
	let { amount, total_title } = $props();
</script>

<div class="flex justify-between items-center">
	<div>
		<p class="leading-8">{total_title}</p>
		<span class="text-sm text-gray-200">/ person</span>
	</div>
	<div class="text-3xl sm:text-5xl text-brand-primary">
		<!--rounds to 3 digits then just cuts the last char off, its accurate enough -->
		${amount.toFixed(3).slice(0, -1)}
	</div>
</div>

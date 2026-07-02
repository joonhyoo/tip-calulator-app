<script lang="ts">
	let { selected = $bindable() } = $props();
	const tips = [5, 10, 15, 25, 50];
	let custom = $state('');
</script>

<fieldset class="grid grid-cols-2 sm:grid-cols-3 gap-4">
	<legend class="pb-4">Select Tip %</legend>
	{#each tips as tip}
		<label
			class="cursor-pointer bg-green-900 text-white text-center rounded-md px-8 py-2 text-2xl hover:bg-[#9fe8df] has-checked:bg-brand-primary has-checked:text-green-900 hover:text-green-900"
		>
			<input type="radio" name="tip-option" bind:group={selected} value={tip} class="sr-only" />
			{tip}%
		</label>
	{/each}
	<label
		class="cursor-pointer bg-gray-50 text-[#596d6e] text-center rounded-md py-2 text-2xl hover:outline-2 outline-brand-primary"
		class:outline-2={custom !== '' && selected === custom}
	>
		<input
			type="text"
			inputmode="numeric"
			name="tip-option"
			placeholder="Custom"
			bind:value={custom}
			class="text-center focus:outline-none text-green-900 w-full"
			onfocus={() => {
				selected = custom;
			}}
			oninput={(e) => {
				selected = (e.currentTarget as HTMLInputElement).value;
			}}
		/>

		<input type="radio" name="tip-option" bind:group={selected} value={custom} class="sr-only" />
	</label>
</fieldset>

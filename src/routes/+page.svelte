<script>
	import TipOptions from './TipOptions.svelte';
	import CustomInput from './CustomInput.svelte';
	import TotalDisplay from './TotalDisplay.svelte';
	import DollarIcon from '$lib/images/icon-dollar.svg';
	import PeopleIcon from '$lib/images/icon-person.svg';

	let bill = $state(null);
	let selected = $state(null);
	let num_ppl = $state(null);

	let bill_amt = $derived(Number(bill) || 0);
	let tip_rate = $derived(Number(selected) / 100 || 0);
	let people = $derived(Number(num_ppl) || 0);

	let tip_pp = $derived(people ? (bill_amt * tip_rate) / people : 0);
	let total_pp = $derived(people ? (bill_amt * (1 + tip_rate)) / people : 0);
</script>

<div class="flex flex-col gap-21 items-center py-16 sm:py-38 h-screen bg-gray-200">
	<div class="text-center text-2xl">
		<span class="block tracking-[0.4em]">SPLI</span>
		<span class="tracking-[0.4em]">TTER</span>
	</div>
	<div class="grid sm:grid-cols-2 gap-8 p-8 rounded-3xl bg-white max-w-230">
		<div class="flex flex-col justify-between sm:p-4 min-h-105">
			<CustomInput input_name={'Bill'} bind:input_val={bill} input_icon={DollarIcon} isFloat />
			<TipOptions bind:selected />
			<CustomInput
				input_name={'Number of People'}
				bind:input_val={num_ppl}
				input_icon={PeopleIcon}
			/>
		</div>
		<div
			class="bg-green-900 text-white px-7 py-9 sm:px-9 sm:py-11 rounded-xl flex flex-col gap-4 justify-between"
		>
			<div class="flex flex-col gap-10">
				<TotalDisplay amount={isFinite(tip_pp) ? tip_pp : 0} total_title="Tip Amount" />
				<TotalDisplay amount={isFinite(total_pp) ? total_pp : 0} total_title="Total" />
			</div>
			<button
				class="py-2 rounded-sm text-xl cursor-pointer bg-brand-primary text-green-900 hover:bg-[#9fe8df]"
				onclick={() => {
					bill = null;
					selected = null;
					num_ppl = null;
				}}>RESET</button
			>
		</div>
	</div>
</div>

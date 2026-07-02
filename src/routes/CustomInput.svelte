<script lang="ts">
	let { input_name, input_val = $bindable(), input_icon, isFloat = false } = $props();

	const numericOnly = (node: HTMLInputElement, { allowFloat = true } = {}) => {
		const handler = (e: InputEvent) => {
			if (!e.data) return;

			const regex = allowFloat ? /^\d*\.?\d{0,2}$/ : /^\d*$/;
			const currVal = node.value;
			const nextValue =
				currVal.slice(0, node.selectionStart ?? 0) + e.data + currVal.slice(node.selectionEnd ?? 0);

			if (!regex.test(nextValue)) {
				e.preventDefault();
			}
		};

		node.addEventListener('beforeinput', handler);

		return {
			update(options: { allowFloat?: boolean }) {
				allowFloat = options.allowFloat ?? true;
			},
			destroy() {
				node.removeEventListener('beforeinput', handler);
			}
		};
	};
</script>

<label>
	<div class="pb-2 text-gray-500">
		{input_name}
	</div>
	<div
		class="bg-gray-50 w-full flex items-center px-4 py-1 outline-brand-primary has-focus:outline-2 rounded-sm"
	>
		<img src={input_icon} alt={'icon for ' + input_name} />
		<input
			type="text"
			inputmode="numeric"
			use:numericOnly={{ allowFloat: isFloat }}
			bind:value={input_val}
			placeholder="0"
			min={0}
			step="any"
			class="text-right text-2xl w-full px-3 focus:outline-none text-green-900"
		/>
	</div>
</label>

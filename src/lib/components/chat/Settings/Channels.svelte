<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { toast } from 'svelte-sonner';

	const API = `/api/v1/bindings`;

	let wechat = { bound: false, wxid: '' };
	let feishu = { bound: false, open_id: '' };
	let loading = true;

	let wechatQR: string | null = null;
	let wechatStatus = '';
	let wechatLoading = false;
	let feishuQR: string | null = null;
	let feishuStatus = '';
	let feishuLoading = false;
	let wechatPolling: ReturnType<typeof setInterval> | null = null;
	let feishuPolling: ReturnType<typeof setInterval> | null = null;

	onMount(() => { loadStatus(); });
	onDestroy(() => { clearTimers(); });

	function clearTimers() {
		if (wechatPolling) { clearInterval(wechatPolling); wechatPolling = null; }
		if (feishuPolling) { clearInterval(feishuPolling); feishuPolling = null; }
	}

	async function loadStatus() {
		try {
			const resp = await fetch(`${API}/status`, { credentials: 'include' });
			if (resp.ok) {
				const data = await resp.json();
				wechat = data.wechat || { bound: false, wxid: '' };
				feishu = data.feishu || { bound: false, open_id: '' };
			}
		} catch (e) { console.error(e); }
		loading = false;
	}

	async function bindWechat() {
		clearTimers();
		wechatQR = null;
		wechatStatus = '';
		wechatLoading = true;
		try {
			const resp = await fetch(`${API}/wechat/bind`, { method: 'POST', credentials: 'include' });
			if (!resp.ok) { toast.error('生成二维码失败'); wechatLoading = false; return; }
			const data = await resp.json();
			wechatQR = data.qr_url || '';
			wechatStatus = '请使用微信扫码';
			wechatLoading = false;
			pollWechat(data.qr_data || '');
		} catch (e) {
			wechatLoading = false;
			toast.error(String(e));
		}
	}

	function pollWechat(qrcode: string) {
		let count = 0;
		wechatPolling = setInterval(async () => {
			count++;
			try {
				const resp = await fetch(`${API}/wechat/bind/status?qrcode=${qrcode}`, { credentials: 'include' });
				const data = await resp.json();
				if (data.status === 'success') {
					wechatStatus = '绑定成功';
					clearInterval(wechatPolling!);
					wechatPolling = null;
					setTimeout(() => { wechatQR = null; loadStatus(); }, 2000);
				} else if (data.status === 'scanned') {
					wechatStatus = '已扫码，请在微信中确认';
				} else if (data.status === 'expired') {
					wechatStatus = '二维码已过期，请重新生成';
					clearInterval(wechatPolling!);
					wechatPolling = null;
				} else if (count > 40) {
					wechatStatus = '超时，请重新生成';
					clearInterval(wechatPolling!);
					wechatPolling = null;
				}
			} catch (e) { console.error(e); }
		}, 3000);
	}

	async function bindFeishu() {
		clearTimers();
		feishuQR = null;
		feishuStatus = '';
		feishuLoading = true;
		try {
			const resp = await fetch(`${API}/feishu/bind`, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				credentials: 'include',
				body: JSON.stringify({ domain: 'feishu' })
			});
			if (!resp.ok) { toast.error('生成二维码失败'); feishuLoading = false; return; }
			const data = await resp.json();
			feishuQR = data.qr_url || '';
			feishuStatus = '请使用飞书扫码';
			feishuLoading = false;
			pollFeishu(data.device_code || '');
		} catch (e) {
			feishuLoading = false;
			toast.error(String(e));
		}
	}

	function pollFeishu(deviceCode: string) {
		let count = 0;
		feishuPolling = setInterval(async () => {
			count++;
			try {
				const resp = await fetch(`${API}/feishu/bind/status?device_code=${deviceCode}`, { credentials: 'include' });
				const data = await resp.json();
				if (data.status === 'success') {
					feishuStatus = '绑定成功';
					clearInterval(feishuPolling!);
					feishuPolling = null;
					setTimeout(() => { feishuQR = null; loadStatus(); }, 2000);
				} else if (data.status === 'expired') {
					feishuStatus = '二维码已过期';
					clearInterval(feishuPolling!);
					feishuPolling = null;
				} else if (count > 40) {
					feishuStatus = '超时';
					clearInterval(feishuPolling!);
					feishuPolling = null;
				}
			} catch (e) { console.error(e); }
		}, 3000);
	}

	async function unbind(platform: string) {
		if (!confirm('确定要解绑吗？')) return;
		try {
			await fetch(`${API}/${platform}`, { method: 'DELETE', credentials: 'include' });
			toast.success('已解绑');
			loadStatus();
		} catch (e) {
			toast.error(String(e));
		}
	}
</script>

<div class="flex flex-col h-full justify-between space-y-3 text-sm">
	<div class=" space-y-3 overflow-y-scroll scrollbar-hidden h-full">

		{#if loading}
			<div class="flex items-center justify-center py-12">
				<svg class="animate-spin h-5 w-5 text-gray-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
					<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
					<path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.297A7.963 7.963 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
				</svg>
			</div>
		{:else}
			<div class=" mb-2.5">
				<div class=" mt-0.5 mb-2.5 text-base font-medium">频道绑定</div>
				<hr class=" border-gray-100/30 dark:border-gray-850/30 my-2" />
				<div class=" text-xs text-gray-500">
					扫码绑定微信或飞书，绑定后可通过平台直接与你的智能体对话。
				</div>
			</div>

			<!-- 微信 -->
			<div class="mb-3">
				<div class=" mt-0.5 mb-2.5 text-base font-medium">微信</div>
				<hr class=" border-gray-100/30 dark:border-gray-850/30 my-2" />

				{#if wechat.bound && !wechatQR}
					<div class="mb-2.5 flex w-full justify-between pr-2">
						<div class=" self-center text-xs font-medium">状态</div>
						<div class="text-xs text-green-500 font-medium">✅ 已绑定</div>
					</div>
					<div class="mb-2.5 flex w-full justify-between pr-2">
						<div class=" self-center text-xs font-medium">微信号</div>
						<div class="text-xs text-gray-500 font-mono">{wechat.wxid}</div>
					</div>
					<div class="flex gap-2 mt-3">
						<button
							class="px-3 py-1.5 text-xs font-medium bg-gray-50 hover:bg-gray-100 dark:bg-gray-850 dark:hover:bg-gray-800 transition rounded-lg"
							on:click={bindWechat}
						>
							重新绑定
						</button>
						<button
							class="px-3 py-1.5 text-xs font-medium text-red-500 hover:text-red-600 transition rounded-lg"
							on:click={() => unbind('wechat')}
						>
							解绑
						</button>
					</div>
				{:else if wechatLoading}
					<div class="flex flex-col items-center py-8 space-y-3">
						<svg class="animate-spin h-8 w-8 text-gray-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
							<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
							<path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.297A7.963 7.963 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
						</svg>
						<div class="text-xs text-gray-500">正在生成二维码...</div>
					</div>
				{:else if wechatQR}
					<div class="flex flex-col items-center space-y-3 py-2">
						<img src={wechatQR} alt="二维码" class="w-44 h-44 rounded-lg bg-white p-2 border border-gray-100 dark:border-gray-800" />
						<div class="text-xs text-gray-500">{wechatStatus}</div>
						<button
							class="text-xs text-gray-400 hover:text-gray-600 underline"
							on:click={() => { wechatQR = null; wechatLoading = false; clearTimers(); }}
						>
							取消
						</button>
					</div>
				{:else}
					<div class="mb-2.5 flex w-full justify-between items-center pr-2">
						<div class=" self-center text-xs font-medium">状态</div>
						<div class="text-xs text-gray-400">未绑定</div>
					</div>
					<button
						class="px-3.5 py-1.5 text-sm font-medium bg-black hover:bg-gray-900 text-white dark:bg-white dark:text-black dark:hover:bg-gray-100 transition rounded-full"
						on:click={bindWechat}
					>
						绑定微信
					</button>
				{/if}
			</div>

			<!-- 飞书 -->
			<div class="mb-3">
				<div class=" mt-0.5 mb-2.5 text-base font-medium">飞书</div>
				<hr class=" border-gray-100/30 dark:border-gray-850/30 my-2" />

				{#if feishu.bound && !feishuQR}
					<div class="mb-2.5 flex w-full justify-between pr-2">
						<div class=" self-center text-xs font-medium">状态</div>
						<div class="text-xs text-green-500 font-medium">✅ 已绑定</div>
					</div>
					<div class="mb-2.5 flex w-full justify-between pr-2">
						<div class=" self-center text-xs font-medium">Open ID</div>
						<div class="text-xs text-gray-500 font-mono">{feishu.open_id}</div>
					</div>
					<div class="flex gap-2 mt-3">
						<button
							class="px-3 py-1.5 text-xs font-medium bg-gray-50 hover:bg-gray-100 dark:bg-gray-850 dark:hover:bg-gray-800 transition rounded-lg"
							on:click={bindFeishu}
						>
							重新绑定
						</button>
						<button
							class="px-3 py-1.5 text-xs font-medium text-red-500 hover:text-red-600 transition rounded-lg"
							on:click={() => unbind('feishu')}
						>
							解绑
						</button>
					</div>
				{:else if feishuLoading}
					<div class="flex flex-col items-center py-8 space-y-3">
						<svg class="animate-spin h-8 w-8 text-gray-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
							<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
							<path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.297A7.963 7.963 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
						</svg>
						<div class="text-xs text-gray-500">正在生成二维码...</div>
					</div>
				{:else if feishuQR}
					<div class="flex flex-col items-center space-y-3 py-2">
						<img src={feishuQR} alt="二维码" class="w-44 h-44 rounded-lg bg-white p-2 border border-gray-100 dark:border-gray-800" />
						<div class="text-xs text-gray-500">{feishuStatus}</div>
						<button
							class="text-xs text-gray-400 hover:text-gray-600 underline"
							on:click={() => { feishuQR = null; feishuLoading = false; clearTimers(); }}
						>
							取消
						</button>
					</div>
				{:else}
					<div class="mb-2.5 flex w-full justify-between items-center pr-2">
						<div class=" self-center text-xs font-medium">状态</div>
						<div class="text-xs text-gray-400">未绑定</div>
					</div>
					<button
						class="px-3.5 py-1.5 text-sm font-medium bg-black hover:bg-gray-900 text-white dark:bg-white dark:text-black dark:hover:bg-gray-100 transition rounded-full"
						on:click={bindFeishu}
					>
						绑定飞书
					</button>
				{/if}
			</div>
		{/if}
	</div>
</div>

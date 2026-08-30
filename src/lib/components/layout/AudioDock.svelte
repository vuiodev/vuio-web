<script lang="ts">
	import { playerStore } from '$lib/stores/playerStore.svelte';
	import { getMediaStreamUrl, getCoverUrl } from '$lib/api/client';
	import { Play, Pause, SkipBack, SkipForward, Volume2, VolumeX, ListMusic, Radio } from '@lucide/svelte';

	let audioEl: HTMLAudioElement;
	let playedPercent = $state(0);
	let bufferedPercent = $state(0);

	let isRadioStream = $derived(
		playerStore.activeAudioItem?.cat === 'radio' ||
		playerStore.activeAudioItem?.mime === 'audio/radio' ||
		playerStore.activeAudioItem?.ext === 'm3u' ||
		playerStore.activeAudioItem?.ext === 'pls' ||
		playerStore.activeAudioItem?.path?.toLowerCase().includes('/radio/') ||
		playerStore.activeAudioItem?.path?.toLowerCase().includes('\\radio\\')
	);

	$effect(() => {
		if (playerStore.activeAudioItem && audioEl) {
			// A live station carries its own absolute URL: it has no library
			// record to stream from, and when it belongs to another VuIO server
			// on the network it is not on this origin at all.
			const streamUrl =
				playerStore.activeAudioItem.stream_url ??
				getMediaStreamUrl(playerStore.activeAudioItem.id);
			const absolute = streamUrl.startsWith('http')
				? streamUrl
				: window.location.origin + streamUrl;
			if (audioEl.src !== absolute) {
				resetBufferProgress();
				audioEl.src = streamUrl;
				if (playerStore.isPlayingAudio) {
					audioEl.play().catch(() => {});
				}
			}
		} else if (!playerStore.activeAudioItem && audioEl && audioEl.src) {
			// Stopping has to detach the source, or the browser keeps the
			// connection open and the station keeps counting a listener.
			audioEl.pause();
			audioEl.removeAttribute('src');
			audioEl.load();
			resetBufferProgress();
		}
	});

	$effect(() => {
		if (audioEl) {
			if (playerStore.isPlayingAudio && audioEl.paused) {
				audioEl.play().catch(() => {});
			} else if (!playerStore.isPlayingAudio && !audioEl.paused) {
				audioEl.pause();
			}
		}
	});

	function handleTimeUpdate() {
		if (audioEl) {
			playerStore.audioProgress = audioEl.currentTime;
			playerStore.audioDuration = audioEl.duration || 0;
			updateBufferProgress();
		}
	}

	function updateBufferProgress() {
		if (!audioEl || !Number.isFinite(audioEl.duration) || audioEl.duration <= 0) {
			resetBufferProgress();
			return;
		}

		const playhead = audioEl.currentTime;
		let bufferedEnd = playhead;
		const tolerance = 0.25;
		for (let index = 0; index < audioEl.buffered.length; index++) {
			const start = audioEl.buffered.start(index);
			const end = audioEl.buffered.end(index);
			if (playhead >= start - tolerance && playhead <= end + tolerance) {
				bufferedEnd = Math.max(playhead, end);
				break;
			}
		}

		playedPercent = Math.min(100, Math.max(0, playhead / audioEl.duration * 100));
		bufferedPercent = Math.min(100, Math.max(playedPercent, bufferedEnd / audioEl.duration * 100));
	}

	function resetBufferProgress() {
		playedPercent = 0;
		bufferedPercent = 0;
	}

	function handleSeek(e: Event) {
		const target = e.target as HTMLInputElement;
		const val = parseFloat(target.value);
		if (audioEl) {
			audioEl.currentTime = val;
			playerStore.audioProgress = val;
		}
	}

	function handleVolume(e: Event) {
		const target = e.target as HTMLInputElement;
		const val = parseFloat(target.value);
		playerStore.volume = val;
		if (audioEl) {
			audioEl.volume = val;
			audioEl.muted = val === 0;
		}
	}

	function toggleMute() {
		playerStore.isMuted = !playerStore.isMuted;
		if (audioEl) {
			audioEl.muted = playerStore.isMuted;
		}
	}

	function formatTime(secs: number): string {
		if (!secs || isNaN(secs)) return '0:00';
		const m = Math.floor(secs / 60);
		const s = Math.floor(secs % 60);
		return `${m}:${s < 10 ? '0' : ''}${s}`;
	}
</script>

<audio
	bind:this={audioEl}
	preload="auto"
	ontimeupdate={handleTimeUpdate}
	ondurationchange={updateBufferProgress}
	onloadedmetadata={updateBufferProgress}
	onprogress={updateBufferProgress}
	onseeking={updateBufferProgress}
	onseeked={updateBufferProgress}
	onended={() => playerStore.nextAudio()}
></audio>

{#if playerStore.activeAudioItem}
	<div class="glass-panel audio-dock">
		<div class="track-info">
			<img
				src={getCoverUrl(playerStore.activeAudioItem.id)}
				alt="Cover"
				class="album-art"
				onerror={(e) => {
					(e.target as HTMLImageElement).src =
						'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="%2364748b" stroke-width="2"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>';
				}}
			/>
			<div class="track-details">
				<span class="track-title">{playerStore.activeAudioItem.title || playerStore.activeAudioItem.name}</span>
				<span class="track-artist">
					{playerStore.activeAudioItem.artist || (isRadioStream ? 'Internet Radio' : 'Unknown Artist')}
					{#if playerStore.activeAudioItem.album}
						— {playerStore.activeAudioItem.album}
					{/if}
				</span>
			</div>
		</div>

		<div class="player-center">
			<div class="control-buttons">
				<button class="btn btn-secondary btn-icon icon-sm" onclick={() => playerStore.prevAudio()} disabled={isRadioStream}>
					<SkipBack size={16} />
				</button>
				<button
					class="btn btn-primary btn-icon icon-lg"
					onclick={() => playerStore.toggleAudioPlay()}
				>
					{#if playerStore.isPlayingAudio}
						<Pause size={20} />
					{:else}
						<Play size={20} />
					{/if}
				</button>
				<button class="btn btn-secondary btn-icon icon-sm" onclick={() => playerStore.nextAudio()} disabled={isRadioStream}>
					<SkipForward size={16} />
				</button>
			</div>

			<div class="progress-container">
				{#if isRadioStream}
					<span class="badge badge-cyan live-badge"><Radio size={12} /> LIVE STREAM</span>
					<span class="time-text live-time">{formatTime(playerStore.audioProgress)}</span>
				{:else}
					<span class="time-text">{formatTime(playerStore.audioProgress)}</span>
					<input
						type="range"
						min="0"
						max={playerStore.audioDuration || 100}
						value={playerStore.audioProgress}
						oninput={handleSeek}
						class="scrubber"
						style={`--played-percent: ${playedPercent}%; --buffered-percent: ${bufferedPercent}%`}
					/>
					<span class="time-text">{formatTime(playerStore.audioDuration)}</span>
				{/if}
			</div>
		</div>

		<div class="player-right">
			<button class="btn btn-secondary btn-icon icon-sm" onclick={toggleMute}>
				{#if playerStore.isMuted || playerStore.volume === 0}
					<VolumeX size={16} />
				{:else}
					<Volume2 size={16} />
				{/if}
			</button>
			<input
				type="range"
				min="0"
				max="1"
				step="0.05"
				value={playerStore.volume}
				oninput={handleVolume}
				class="volume-slider"
			/>
			<button
				class="btn btn-secondary btn-icon icon-sm {playerStore.isQueueOpen ? 'active' : ''}"
				onclick={() => playerStore.toggleQueue()}
				title="Queue"
			>
				<ListMusic size={16} />
			</button>
		</div>
	</div>
{/if}

<style>
	.audio-dock {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		height: 80px;
		z-index: 150;
		display: grid;
		grid-template-columns: 280px 1fr 240px;
		align-items: center;
		padding: 0 24px;
		gap: 20px;
		border-top: 1px solid var(--border-glass);
		box-shadow: 0 -8px 32px rgba(0, 0, 0, 0.5);
	}

	.track-info {
		display: flex;
		align-items: center;
		gap: 14px;
		overflow: hidden;
	}

	.album-art {
		width: 52px;
		height: 52px;
		border-radius: var(--radius-sm);
		object-fit: cover;
		background: rgba(255, 255, 255, 0.05);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
	}

	.track-details {
		display: flex;
		flex-direction: column;
		overflow: hidden;
	}

	.track-title {
		font-size: 0.9rem;
		font-weight: 700;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.track-artist {
		font-size: 0.78rem;
		color: var(--text-secondary);
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.player-center {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 6px;
	}

	.control-buttons {
		display: flex;
		align-items: center;
		gap: 12px;
	}

	.icon-sm {
		width: 32px;
		height: 32px;
	}

	.icon-lg {
		width: 40px;
		height: 40px;
	}

	.progress-container {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 10px;
		width: 100%;
		max-width: 540px;
	}

	.live-badge {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		font-size: 0.75rem;
		padding: 4px 10px;
	}

	.live-time {
		font-weight: 700;
		color: var(--accent-cyan);
		font-size: 0.85rem;
		width: auto;
	}

	.time-text {
		font-size: 0.75rem;
		color: var(--text-muted);
		width: 36px;
		text-align: center;
	}

	.scrubber, .volume-slider {
		flex: 1;
		height: 4px;
		border-radius: var(--radius-full);
		accent-color: var(--accent-cyan);
		cursor: pointer;
	}

	.scrubber {
		-webkit-appearance: none;
		appearance: none;
		background: linear-gradient(to right,
			var(--accent-cyan) 0,
			var(--accent-cyan) var(--played-percent, 0%),
			rgba(255, 255, 255, 0.35) var(--played-percent, 0%),
			rgba(255, 255, 255, 0.35) var(--buffered-percent, 0%),
			rgba(255, 255, 255, 0.12) var(--buffered-percent, 0%),
			rgba(255, 255, 255, 0.12) 100%);
	}

	.scrubber::-webkit-slider-runnable-track {
		height: 4px;
		background: transparent;
	}

	.scrubber::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: 12px;
		height: 12px;
		margin-top: -4px;
		border: 0;
		border-radius: 50%;
		background: #ffffff;
	}

	.scrubber::-moz-range-track {
		height: 4px;
		background: transparent;
	}

	.scrubber::-moz-range-thumb {
		width: 12px;
		height: 12px;
		border: 0;
		border-radius: 50%;
		background: #ffffff;
	}

	.player-right {
		display: flex;
		align-items: center;
		gap: 10px;
		justify-content: flex-end;
	}

	.volume-slider {
		width: 80px;
	}
</style>

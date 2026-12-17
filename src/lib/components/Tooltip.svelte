<script lang="ts">
	import { onMount } from 'svelte';
	import type { Snippet } from 'svelte';

	let {
		text,
		children,
		toggleOnTouch = false
	}: {
		text: string;
		children: Snippet<[{ open: boolean }]>;
		toggleOnTouch?: boolean;
	} = $props();

	let containerEl = $state<HTMLSpanElement | null>(null);
	let tooltipEl = $state<HTMLDivElement | null>(null);
	let isHovered = $state(false);
	let isFocused = $state(false);
	let isTouchDevice = $state(false);
	let isTouchTooltipOpen = $state(false);
	let tooltipShiftX = $state(0);
	let tooltipCaretX = $state(0);

	const showTooltip = $derived(isHovered || isFocused || isTouchTooltipOpen);

	function updateTooltipShift(): void {
		if (!tooltipEl || !containerEl || !showTooltip || typeof window === 'undefined') {
			tooltipShiftX = 0;
			tooltipCaretX = 0;
			return;
		}

		const hostRect = containerEl.getBoundingClientRect();
		const tooltipWidth = tooltipEl.offsetWidth;
		const edgePadding = 8;
		const hostCenter = hostRect.left + hostRect.width / 2;
		const unshiftedLeft = hostCenter - tooltipWidth / 2;
		let shift = 0;

		if (unshiftedLeft < edgePadding) {
			shift += edgePadding - unshiftedLeft;
		}

		const shiftedRight = unshiftedLeft + tooltipWidth + shift;
		if (shiftedRight > window.innerWidth - edgePadding) {
			shift -= shiftedRight - (window.innerWidth - edgePadding);
		}

		tooltipShiftX = Math.round(shift);

		const maxCaret = Math.max(0, tooltipWidth / 2 - 12);
		const caret = Math.max(-maxCaret, Math.min(maxCaret, -tooltipShiftX));
		tooltipCaretX = Math.round(caret);
	}

	$effect(() => {
		if (!showTooltip || typeof window === 'undefined') {
			tooltipShiftX = 0;
			tooltipCaretX = 0;
			return;
		}

		const rafId = window.requestAnimationFrame(() => {
			updateTooltipShift();
		});
		const timeoutId = window.setTimeout(() => {
			updateTooltipShift();
		}, 300);
		const handleResize = () => {
			updateTooltipShift();
		};

		window.addEventListener('resize', handleResize);

		return () => {
			window.cancelAnimationFrame(rafId);
			window.clearTimeout(timeoutId);
			window.removeEventListener('resize', handleResize);
		};
	});

	function handleEnter(): void {
		if (isTouchDevice) {
			return;
		}

		isHovered = true;
	}

	function handleLeave(): void {
		if (isTouchDevice) {
			return;
		}

		isHovered = false;
	}

	function handleFocusIn(): void {
		isFocused = true;
	}

	function handleFocusOut(event: FocusEvent): void {
		const next = event.relatedTarget;
		if (next instanceof Node && containerEl?.contains(next)) {
			return;
		}

		isFocused = false;
	}

	function handlePointerDown(event: PointerEvent): void {
		if (!toggleOnTouch || !isTouchDevice || event.pointerType === 'mouse') {
			return;
		}

		event.preventDefault();
		isHovered = false;
		isTouchTooltipOpen = !isTouchTooltipOpen;
	}

	onMount(() => {
		const touchMedia = window.matchMedia('(hover: none), (pointer: coarse)');
		const syncTouchDevice = () => {
			isTouchDevice = touchMedia.matches || navigator.maxTouchPoints > 0;
			if (!isTouchDevice) {
				isTouchTooltipOpen = false;
			}
		};

		syncTouchDevice();
		touchMedia.addEventListener('change', syncTouchDevice);

		if (!toggleOnTouch) {
			return () => {
				touchMedia.removeEventListener('change', syncTouchDevice);
			};
		}

		const closeTouchTooltip = () => {
			isTouchTooltipOpen = false;
		};
		const handleDocumentPointerDown = (event: PointerEvent) => {
			if (!isTouchTooltipOpen) {
				return;
			}

			const targetNode = event.target;
			if (targetNode instanceof Node && containerEl?.contains(targetNode)) {
				return;
			}

			isTouchTooltipOpen = false;
		};
		const handleWindowKeyDown = (event: KeyboardEvent) => {
			if (event.key === 'Escape') {
				closeTouchTooltip();
			}
		};

		document.addEventListener('pointerdown', handleDocumentPointerDown, true);
		window.addEventListener('scroll', closeTouchTooltip, { passive: true });
		window.addEventListener('resize', closeTouchTooltip, { passive: true });
		window.addEventListener('blur', closeTouchTooltip);
		window.addEventListener('keydown', handleWindowKeyDown);

		return () => {
			touchMedia.removeEventListener('change', syncTouchDevice);
			document.removeEventListener('pointerdown', handleDocumentPointerDown, true);
			window.removeEventListener('scroll', closeTouchTooltip);
			window.removeEventListener('resize', closeTouchTooltip);
			window.removeEventListener('blur', closeTouchTooltip);
			window.removeEventListener('keydown', handleWindowKeyDown);
		};
	});
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<span
	bind:this={containerEl}
	class={`tooltip-host ${showTooltip ? 'tooltip-host-open' : ''}`}
	onmouseenter={handleEnter}
	onmouseleave={handleLeave}
	onfocusin={handleFocusIn}
	onfocusout={handleFocusOut}
	onpointerdown={handlePointerDown}
>
	{@render children({ open: showTooltip })}

	<div class="tooltip-anchor" aria-hidden={!showTooltip}>
		<div
			style={`--tooltip-shift-x: ${tooltipShiftX}px; --tooltip-caret-x: ${tooltipCaretX}px;`}
			class={`tooltip-motion tooltip-motion-anim-tilt-unfold ${showTooltip ? 'tooltip-motion-visible' : ''}`}
		>
			<div bind:this={tooltipEl} class="tooltip" role="tooltip" aria-hidden={!showTooltip}>
				{text}
				<span class="tooltip-caret" aria-hidden="true"></span>
			</div>
		</div>
	</div>
</span>

<style>
	.tooltip-host {
		position: relative;
		display: inline-flex;
		align-self: center;
		line-height: 0;
	}

	.tooltip-host-open {
		z-index: 5;
	}

	.tooltip-anchor {
		position: absolute;
		left: 0;
		right: 0;
		bottom: calc(100% + 0.55rem);
		display: flex;
		justify-content: center;
		pointer-events: none;
		z-index: 4;
	}

	.tooltip-motion {
		width: max-content;
		transform: translate(var(--tooltip-shift-x, 0px), 8px) scale(0.96);
		transform-origin: 50% 100%;
		opacity: 0;
		filter: none;
		transition:
			opacity 170ms ease,
			transform 210ms cubic-bezier(0.22, 1, 0.36, 1),
			filter 210ms ease;
		will-change: transform, opacity, filter;
	}

	.tooltip {
		--tooltip-border: color-mix(in srgb, var(--color-midnight-200) 44%, var(--color-midnight-400));
		--tooltip-bg-solid: var(--color-midnight-700);
		position: relative;
		white-space: nowrap;
		padding: 0.25rem 0.5rem;
		font-size: 1rem;
		font-weight: 600;
		line-height: 1.2;
		color: var(--color-platinum);
		background: var(--tooltip-bg-solid);
		border: 1px solid var(--tooltip-border);
		border-radius: 0.45rem;
		box-shadow: 0 10px 22px -14px rgba(0, 0, 0, 0.75);
		backface-visibility: visible;
	}

	.tooltip-caret {
		position: absolute;
		top: 100%;
		left: 50%;
		width: 0.58rem;
		height: 0.58rem;
		background: var(--tooltip-bg-solid);
		border-right: 1px solid var(--tooltip-border);
		border-bottom: 1px solid var(--tooltip-border);
		border-bottom-right-radius: 0.1rem;
		transform: translate(calc(-50% + var(--tooltip-caret-x, 0px)), -42%) rotate(45deg);
		pointer-events: none;
	}

	.tooltip-motion-visible {
		opacity: 1;
		transform: translate(var(--tooltip-shift-x, 0px), 0) scale(1);
		filter: none;
	}

	.tooltip-motion-anim-tilt-unfold:not(.tooltip-motion-visible) {
		transform: translate(var(--tooltip-shift-x, 0px), 14px) perspective(720px) rotateX(-42deg)
			rotateZ(-2deg);
	}

	.tooltip-motion-anim-tilt-unfold.tooltip-motion-visible {
		animation: tooltip-tilt-unfold-motion 280ms cubic-bezier(0.22, 1.06, 0.3, 1) 1;
	}

	@keyframes tooltip-tilt-unfold-motion {
		0% {
			opacity: 0;
			transform: translate(var(--tooltip-shift-x, 0px), 14px) perspective(720px) rotateY(-42deg)
				rotateZ(-50deg);
		}

		70% {
			opacity: 1;
			transform: translate(var(--tooltip-shift-x, 0px), -1px) perspective(720px) rotateX(7deg)
				rotateZ(0.5deg);
		}

		100% {
			transform: translate(var(--tooltip-shift-x, 0px), 0);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.tooltip-motion {
			transition: none;
			transform: translate(var(--tooltip-shift-x, 0px), 0);
			filter: none;
		}

		.tooltip-motion.tooltip-motion-visible {
			animation: none;
		}
	}
</style>

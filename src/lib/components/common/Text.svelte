<script lang="ts">
	import { onMount } from 'svelte';
	import { getTruffle, onTruffleReady } from '$lib/initialize.svelte';
	import type { ClassValue } from 'svelte/elements';

	export interface HabboTextProps {
		text?: string
		styleName?: string
		children?: any
		fontSize?: number
		bold?: boolean
		italic?: boolean
		pointer?: boolean
		underline?: boolean
		color?: string | number
		fontFamily?: string
		wordWrap?: boolean
		width?: number
		textAlign?: 'left' | 'center' | 'right'
		leading?: number
		class?: ClassValue
		element?: HTMLCanvasElement | null
	}

	let {
		text = '',
		styleName = 'u_regular',
		fontSize = 14,
		bold = false,
		italic = false,
		underline = false,
		color = '#000000' as string | number,
		fontFamily = 'Ubuntu',
		wordWrap = false,
		pointer = false,
		width = undefined as number | undefined,
		textAlign = 'left' as 'left' | 'center' | 'right',
		leading = undefined as number | undefined,
		class: classes = '',
		children = undefined as any,
		element = $bindable<HTMLCanvasElement | null>(null),
	}: HabboTextProps = $props()

	let isReady = $state(false)

	let slotEl: HTMLElement | null = null

	onMount(async () => {
		await new Promise<void>(resolve => onTruffleReady(() => resolve()))
		isReady = true
	})

	const hexToNumber = (hex: string | number): number => {
		if (typeof hex === 'number') return hex
		hex = hex.toString().trim()
		if (hex.startsWith('#')) return parseInt(hex.slice(1), 16) || 0
		if (hex.startsWith('rgb')) {
			const m = hex.match(/\d+/g)
			if (m) return (parseInt(m[0]) << 16) | (parseInt(m[1]) << 8) | parseInt(m[2])
		}
		return 0
	}

	$effect(() => {
		if (!isReady) return
		const truffle = getTruffle()
		if (!truffle) return

		const el = element
		if (!el) return

		// If the component has children, read them and prefer that content
		const rawSlot = slotEl ? slotEl.innerHTML.trim() : ''
		const slotText = slotEl ? (slotEl.textContent || '').trim() : ''
		const useMarkup = rawSlot && rawSlot !== slotText
		const drawText = slotText || text

		// use provided `styleName` (no aliasing)

		const truffleStyle = {
			fontSize,
			bold,
			italic,
			underline,
			cursor: pointer ? 'pointer' : 'default',
			color: hexToNumber(color),
			fontFamily,
			wordWrap,
			...(width !== undefined ? { width } : {}),
			textAlign,
			...(leading !== undefined ? { leading } : {})
		}

		const baseStyle = truffle.resolveStyle(styleName, truffleStyle)
		const layout = truffle.measure(drawText, baseStyle)

		const cw = Math.max(1, Math.ceil(layout.width || layout.textWidth || 1))
		const ch = Math.max(1, Math.ceil(layout.height || layout.textHeight || 1))

		// Handle high-DPI displays so text doesn't get clipped and stays sharp
		const dpr = typeof window !== 'undefined' ? Math.max(1, window.devicePixelRatio || 1) : 1

		el.width = cw * dpr
		el.height = ch * dpr
		el.style.width = `${cw}px`
		el.style.height = `${ch}px`

		const ctx = el.getContext('2d')
		if (!ctx) return
		ctx.save()
		ctx.scale(dpr, dpr)
		ctx.imageSmoothingEnabled = false

		// Draw at y=0 — Truffle layouts are measured in CSS pixels; scaling handles DPI
		if (useMarkup && typeof (truffle as any).drawRichText === 'function') {
			;(truffle as any).drawRichText(ctx, rawSlot, { x: 0, y: 0, style: baseStyle })
		} else {
			truffle.drawText(ctx, drawText, { x: 0, y: 0, style: baseStyle })
		}
		ctx.restore()
	})
</script>

<span bind:this={slotEl} aria-hidden="true" style="display:none">{@render children?.()}</span>
<canvas bind:this={element} class={['inline-block text-black', classes].filter(Boolean).join(' ')}></canvas>

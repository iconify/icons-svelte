<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nur9po_9e.css';
import '../../css/s/sq_u8wbsb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nur9po_9e"/><path class="sq_u8wbsb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:truck-contrast" {...props}></Icon>

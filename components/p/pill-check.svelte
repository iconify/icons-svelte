<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dpd3aubmt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dpd3aubmt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pill-check" {...props}></Icon>

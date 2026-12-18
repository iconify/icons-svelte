<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rttpm5tdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rttpm5tdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-check" {...props}></Icon>

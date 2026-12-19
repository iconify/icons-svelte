<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sryfs1bbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sryfs1bbh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:voice-cricle-bold" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uhmj983qh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uhmj983qh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:text-to-music-solid" {...props}></Icon>

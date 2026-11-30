<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iiiq1-4zb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iiiq1-4zb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:history-pause-solid" {...props}></Icon>

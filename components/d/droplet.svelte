<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yok9c4b_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yok9c4b_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:droplet" {...props}></Icon>

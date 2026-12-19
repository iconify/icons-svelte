<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pc4xzuzej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pc4xzuzej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:vibe-vibe-bold" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xlh5qeb3x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xlh5qeb3x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wanchain-wan-2-outline" {...props}></Icon>

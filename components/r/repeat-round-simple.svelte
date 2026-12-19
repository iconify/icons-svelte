<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vfbm4_b2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vfbm4_b2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-round-simple" {...props}></Icon>

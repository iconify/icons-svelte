<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bsxy-gbjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bsxy-gbjb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-chevron-diverge-down-simple" {...props}></Icon>

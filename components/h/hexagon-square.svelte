<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/ju8x--nzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ju8x--nzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-square" {...props}></Icon>

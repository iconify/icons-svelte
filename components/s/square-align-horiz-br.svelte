<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o2rtov0bl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o2rtov0bl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-horiz-br" {...props}></Icon>

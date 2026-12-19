<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t8liwnpjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t8liwnpjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-horiz-tl" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k5n1hd56e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k5n1hd56e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-center" {...props}></Icon>

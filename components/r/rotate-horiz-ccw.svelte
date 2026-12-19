<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l_o-wm3wc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l_o-wm3wc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rotate-horiz-ccw" {...props}></Icon>

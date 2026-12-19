<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j47ku44_w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j47ku44_w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-horiz-striped-curve-simple" {...props}></Icon>

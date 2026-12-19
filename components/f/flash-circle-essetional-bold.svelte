<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ys90jqhqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ys90jqhqr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flash-circle-essetional-bold" {...props}></Icon>

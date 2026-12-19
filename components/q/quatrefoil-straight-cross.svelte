<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mj8m5jkfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mj8m5jkfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil-straight-cross" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r5enodf5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r5enodf5w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airplane-outline" {...props}></Icon>

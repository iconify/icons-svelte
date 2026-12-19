<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cbph7fbgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cbph7fbgb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:network-traffic-up" {...props}></Icon>

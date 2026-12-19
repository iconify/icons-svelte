<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oris8_zmb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oris8_zmb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-circles-link-curve" {...props}></Icon>

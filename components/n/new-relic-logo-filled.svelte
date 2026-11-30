<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vwl1ccbvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vwl1ccbvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:new-relic-logo-filled" {...props}></Icon>

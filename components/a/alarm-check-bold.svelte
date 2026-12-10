<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whir0nssk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="whir0nssk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-check-bold" {...props}></Icon>

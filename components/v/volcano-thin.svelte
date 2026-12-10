<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l1vugt3wi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="l1vugt3wi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:volcano-thin" {...props}></Icon>

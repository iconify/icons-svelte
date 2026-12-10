<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pvh7bs1qm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="pvh7bs1qm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-user-fill" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqq7accev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tqq7accev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jamf" {...props}></Icon>

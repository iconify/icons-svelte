<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pf6r5_bbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pf6r5_bbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jamf-light" {...props}></Icon>

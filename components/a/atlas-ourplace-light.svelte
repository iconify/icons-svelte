<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q10zdcn9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="q10zdcn9i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:atlas-ourplace-light" {...props}></Icon>

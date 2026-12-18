<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mhwllfv8b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="mhwllfv8b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:navex-light" {...props}></Icon>

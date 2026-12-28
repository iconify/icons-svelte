<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xr2_4mb8m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="xr2_4mb8m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jobrat-light" {...props}></Icon>

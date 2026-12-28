<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0w4n8bjf.css';
import '../../css/i/i7jhbh_wb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="f0w4n8bjf"/><path class="i7jhbh_wb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:safebucket" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/ve36z2ozl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ve36z2ozl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mausbot-dark" {...props}></Icon>

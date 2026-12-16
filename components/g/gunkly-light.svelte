<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ogko4ybpn.css';
import '../../css/c/cafarnbck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ogko4ybpn"/><path class="cafarnbck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:gunkly-light" {...props}></Icon>

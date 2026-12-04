<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qe6ha1b3n.css';
import '../../css/u/uxyzvlbgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="qe6ha1b3n"/><path class="uxyzvlbgr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:xquik" {...props}></Icon>

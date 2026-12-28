<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xyob15ncd.css';
import '../../css/w/wlaz_3oqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="xyob15ncd"/><path class="wlaz_3oqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:freellmapi-dark" {...props}></Icon>

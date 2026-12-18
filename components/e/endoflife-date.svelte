<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nm-sxnb1h.css';
import '../../css/r/rlprbn65w.css';
import '../../css/z/zws2ybbus.css';
import '../../css/a/a7_2_ccsx.css';
import '../../css/m/mksls7o0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="nm-sxnb1h"/><path class="rlprbn65w"/><path class="zws2ybbus"/><path class="a7_2_ccsx"/><path class="mksls7o0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:endoflife-date" {...props}></Icon>

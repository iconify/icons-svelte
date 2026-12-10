<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv9qcacyl.css';
import '../../css/n/n2bn49brd.css';
import '../../css/a/a6u5w4-5s.css';
import '../../css/k/kpfglzk7o.css';
import '../../css/c/crfxkzbhl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<g class="nv9qcacyl"><path class="n2bn49brd"/><path class="a6u5w4-5s"/><path class="kpfglzk7o"/></g><path class="crfxkzbhl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:vc-1x1" {...props}></Icon>

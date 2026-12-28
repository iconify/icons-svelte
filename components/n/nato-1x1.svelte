<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fs_wa9tld.css';
import '../../css/l/lun81e-uv.css';
import '../../css/f/fxzz04bfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="fs_wa9tld"/><path class="lun81e-uv"/><path class="fxzz04bfq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:nato-1x1" {...props}></Icon>

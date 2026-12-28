<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/h/hedzgfzpk.css';
import '../../css/t/t2k7_532k.css';
import '../../css/p/pjiexb_ak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="hedzgfzpk"/><path class="t2k7_532k"/><path class="pjiexb_ak"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:mh-4x3" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/c/cspbzacfq.css';
import '../../css/t/tl-j-j9mw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="cspbzacfq"/><path class="tl-j-j9mw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:gb-eng-4x3" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/i/ihyt9rbzh.css';
import '../../css/y/yy75yt53e.css';
import '../../css/b/b468bpbbm.css';
import '../../css/f/fhgx8cc5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="ihyt9rbzh"/><path class="yy75yt53e"/><path class="b468bpbbm"/><path class="fhgx8cc5d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:menu-broken" {...props}></Icon>

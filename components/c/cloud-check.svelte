<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/k/ktwy8yb3j.css';
import '../../css/i/iqhbohbfd.css';
import '../../css/h/haezs7p7l.css';
import '../../css/d/d2pxw1d9w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="ktwy8yb3j"/><path class="iqhbohbfd"/><path class="haezs7p7l"/><path class="d2pxw1d9w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cloud-check" {...props}></Icon>

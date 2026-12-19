<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/s/s7lp8vbal.css';
import '../../css/w/wq8fpf06g.css';
import '../../css/n/nbd31nepy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="s7lp8vbal"/><path class="wq8fpf06g"/><path class="nbd31nepy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-twotone" {...props}></Icon>

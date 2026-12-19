<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/g/gec1o3bcv.css';
import '../../css/n/nodu-zbkv.css';
import '../../css/d/dcqt_92gi.css';
import '../../css/u/uwhalab2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="gec1o3bcv"/><path class="nodu-zbkv"/></g><path class="dcqt_92gi"/><path class="uwhalab2g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:diamonds-duotone" {...props}></Icon>

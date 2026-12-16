<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wssn1ma5s.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bsyas4bkz.css';
import '../../css/r/rvw7kybgw.css';
import '../../css/m/m6zw-fbmd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary wssn1ma5s"/><g class="dt0cm9dhy primary"><path class="bsyas4bkz"/><path class="rvw7kybgw"/><path class="m6zw-fbmd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:lunar-node-duo" {...props}></Icon>

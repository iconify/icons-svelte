<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hun2z5r2p.css';
import '../../css/c/cmik47b1j.css';
import '../../css/z/zs9n7mi1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="hun2z5r2p"/><circle class="cmik47b1j"/><path class="zs9n7mi1e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:couple" {...props}></Icon>

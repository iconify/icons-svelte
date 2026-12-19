<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/s0jt3dihx.css';
import '../../css/p/pdvs1rbzx.css';
import '../../css/p/pln8xqbmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s0jt3dihx"/><path class="pdvs1rbzx"/><path class="pln8xqbmn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ethereum-classic-etc-outline" {...props}></Icon>

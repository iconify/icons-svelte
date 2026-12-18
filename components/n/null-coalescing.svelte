<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/ttuihb_6j.css';
import '../../css/x/xt_zt6o-w.css';
import '../../css/r/rvyah-wxp.css';
import '../../css/s/s00-91b9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ttuihb_6j"/><circle class="xt_zt6o-w"/><path class="rvyah-wxp"/><circle class="s00-91b9z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:null-coalescing" {...props}></Icon>

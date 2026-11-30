<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/za6ihvmwc.css';
import '../../css/h/hdfbvmbdo.css';
import '../../css/t/t1h_jqbgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="za6ihvmwc"/><path class="hdfbvmbdo"/><path class="t1h_jqbgm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heart-minus-filled" {...props}></Icon>

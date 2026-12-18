<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hjrimdb0k.css';
import '../../css/l/lg-lj_b5k.css';
import '../../css/q/qd_j5b9yf.css';
import '../../css/z/zfih_gpxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hjrimdb0k"/><rect class="lg-lj_b5k"/><rect class="qd_j5b9yf"/><path class="zfih_gpxy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:stack-trace" {...props}></Icon>

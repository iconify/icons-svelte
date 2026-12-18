<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bo194_vmi.css';
import '../../css/q/qn5pn9o9t.css';
import '../../css/p/pxjisubfp.css';
import '../../css/b/bnrcx6buv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bo194_vmi"/><path class="qn5pn9o9t"/><circle class="pxjisubfp"/><path class="bnrcx6buv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:video-call" {...props}></Icon>

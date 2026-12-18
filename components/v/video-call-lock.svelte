<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gor_t79jn.css';
import '../../css/p/pxjisubfp.css';
import '../../css/m/mdujcimcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gor_t79jn"/><circle class="pxjisubfp"/><path class="mdujcimcv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:video-call-lock" {...props}></Icon>

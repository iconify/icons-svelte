<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oeof9sb3t.css';
import '../../css/w/wibkl7bvb.css';
import '../../css/q/qwuwo3dkw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oeof9sb3t"/><path class="wibkl7bvb"/><path class="qwuwo3dkw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-search" {...props}></Icon>

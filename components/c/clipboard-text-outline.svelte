<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/ga476kbmy.css';
import '../../css/w/wj40qj2we.css';
import '../../css/z/z3xgsmbkk.css';
import '../../css/e/eq2gdcbxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ga476kbmy"/><path class="wj40qj2we"/><path class="z3xgsmbkk"/><path class="eq2gdcbxn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clipboard-text-outline" {...props}></Icon>

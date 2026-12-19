<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d765t5pew.css';
import '../../css/a/aad6y7bzk.css';
import '../../css/q/qkj1ntbor.css';
import '../../css/q/qawax2b6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d765t5pew"/><path class="aad6y7bzk"/><path class="qkj1ntbor"/><path class="qawax2b6m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maximize-circle-bulk" {...props}></Icon>

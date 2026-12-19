<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/re3i00biu.css';
import '../../css/o/o18hzqbxf.css';
import '../../css/r/rh9cileug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="re3i00biu"/><path class="o18hzqbxf"/><path class="rh9cileug"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-outgoing-bulk" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4iqlcc_b.css';
import '../../css/c/ccl4j996p.css';
import '../../css/z/zx2ofzb2s.css';
import '../../css/d/d5so2rb3x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4iqlcc_b"/><path class="ccl4j996p"/><circle class="zx2ofzb2s"/><circle class="d5so2rb3x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:walrus" {...props}></Icon>

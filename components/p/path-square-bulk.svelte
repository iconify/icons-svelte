<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/g/gzn_f-p6u.css';
import '../../css/o/oknge-hxl.css';
import '../../css/i/i6_0l0yog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="gzn_f-p6u"/><path class="oknge-hxl"/><path class="i6_0l0yog"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:path-square-bulk" {...props}></Icon>

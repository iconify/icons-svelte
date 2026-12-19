<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pxe0lybzl.css';
import '../../css/n/nrbydnbvg.css';
import '../../css/j/jd9_lwagk.css';
import '../../css/o/ox1hglbss.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pxe0lybzl"/><path class="nrbydnbvg"/><path class="jd9_lwagk"/><path class="ox1hglbss"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clock-twotone" {...props}></Icon>

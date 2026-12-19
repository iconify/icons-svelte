<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/t/tqe9rbcvk.css';
import '../../css/y/ymyia7byq.css';
import '../../css/t/tz25avbzr.css';
import '../../css/f/ffd0zcbnx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="tqe9rbcvk"/><path class="ymyia7byq"/><path class="tz25avbzr"/><path class="ffd0zcbnx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:strongbox" {...props}></Icon>

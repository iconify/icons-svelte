<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5cy-rbvm.css';
import '../../css/l/lhg912b7d.css';
import '../../css/t/t69otlbxx.css';
import '../../css/p/pwlh_-bkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b5cy-rbvm"/><path class="lhg912b7d"/><path class="t69otlbxx"/><path class="pwlh_-bkh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gemini-twotone" {...props}></Icon>

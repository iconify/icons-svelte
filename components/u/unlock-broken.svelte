<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qdb82y5fn.css';
import '../../css/c/cr377tu4x.css';
import '../../css/l/ldrzt-b-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qdb82y5fn"/><path class="cr377tu4x"/><path class="ldrzt-b-y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:unlock-broken" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lhyx2vbqt.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/x/xp_sz3boq.css';
import '../../css/f/fn12kfotr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lhyx2vbqt"/><g class="n52mgrb1s"><path class="xp_sz3boq"/><path class="fn12kfotr"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:export-2-twotone" {...props}></Icon>

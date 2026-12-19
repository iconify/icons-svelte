<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dsgiclbbz.css';
import '../../css/o/od4ec7bnk.css';
import '../../css/p/p6zcjbcxg.css';
import '../../css/f/f7ptcb-yc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dsgiclbbz"/><path class="od4ec7bnk"/><path class="p6zcjbcxg"/><path class="f7ptcb-yc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-twotone" {...props}></Icon>

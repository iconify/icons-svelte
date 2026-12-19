<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lbl1ubbix.css';
import '../../css/l/l_mm-cbxh.css';
import '../../css/n/nowwtabic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lbl1ubbix"/><path class="l_mm-cbxh"/><path class="nowwtabic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-tick" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hyf70nbdk.css';
import '../../css/j/j4xod9b6y.css';
import '../../css/l/l_mm-cbxh.css';
import '../../css/n/nowwtabic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hyf70nbdk"/><path class="j4xod9b6y"/><path class="l_mm-cbxh"/><path class="nowwtabic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-add" {...props}></Icon>

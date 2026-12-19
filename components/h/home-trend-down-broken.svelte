<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i_k2bdccx.css';
import '../../css/v/vkbms9biy.css';
import '../../css/b/b6rns6bmi.css';
import '../../css/l/l4manjb2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i_k2bdccx"/><path class="vkbms9biy"/><path class="b6rns6bmi"/><path class="l4manjb2w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-trend-down-broken" {...props}></Icon>

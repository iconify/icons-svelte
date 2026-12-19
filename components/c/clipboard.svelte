<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fo1d_6bwx.css';
import '../../css/x/xjk7mj0_v.css';
import '../../css/s/s-4bh2bgk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fo1d_6bwx"/><path class="xjk7mj0_v"/><path class="s-4bh2bgk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clipboard" {...props}></Icon>

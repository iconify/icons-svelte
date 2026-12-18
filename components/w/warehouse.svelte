<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h7bwgltxm.css';
import '../../css/r/r4ka4wblm.css';
import '../../css/s/s8rfwpbau.css';
import '../../css/k/krtzt1liu.css';
import '../../css/m/mjgpoebvm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h7bwgltxm"/><path class="r4ka4wblm"/><path class="s8rfwpbau"/><path class="krtzt1liu"/><path class="mjgpoebvm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:warehouse" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hgdxl5dfj.css';
import '../../css/o/o644yu6mk.css';
import '../../css/m/mn4vhub1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hgdxl5dfj"/><path class="o644yu6mk"/><path class="mn4vhub1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-square-twotone" {...props}></Icon>

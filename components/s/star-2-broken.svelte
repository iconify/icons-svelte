<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vtgxm9b3d.css';
import '../../css/j/j8ie-qoaa.css';
import '../../css/h/h25x8lbnv.css';
import '../../css/i/i0b6uibpu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vtgxm9b3d"/><path class="j8ie-qoaa"/><path class="h25x8lbnv"/><path class="i0b6uibpu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-2-broken" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxxtk056v.css';
import '../../css/z/zkkmjm0ev.css';
import '../../css/y/y0btbbciq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxxtk056v"/><path class="zkkmjm0ev"/><path class="y0btbbciq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:clipboard-import" {...props}></Icon>

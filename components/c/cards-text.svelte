<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vzj65qxjg.css';
import '../../css/y/yx-m5ccfb.css';
import '../../css/z/zmz0yw5aw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vzj65qxjg"/><path class="yx-m5ccfb"/><path class="zmz0yw5aw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cards-text" {...props}></Icon>

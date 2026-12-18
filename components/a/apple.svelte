<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rgwlzie0l.css';
import '../../css/a/aonx9cckk.css';
import '../../css/n/npb7lyb3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rgwlzie0l"/><path class="aonx9cckk"/><path class="npb7lyb3d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:apple" {...props}></Icon>

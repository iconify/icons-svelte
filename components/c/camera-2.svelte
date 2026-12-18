<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4qnnrb5s.css';
import '../../css/w/w9-y7wb_f.css';
import '../../css/t/ts333bcry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4qnnrb5s"/><path class="w9-y7wb_f"/><path class="ts333bcry"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:camera-2" {...props}></Icon>

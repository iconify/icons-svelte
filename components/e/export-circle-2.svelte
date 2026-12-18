<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hlv0crvyh.css';
import '../../css/g/g3g95wb_r.css';
import '../../css/z/zfeaaei1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hlv0crvyh"/><path class="g3g95wb_r"/><path class="zfeaaei1w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:export-circle-2" {...props}></Icon>

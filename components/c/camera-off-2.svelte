<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4qnnrb5s.css';
import '../../css/b/byajpt_sl.css';
import '../../css/r/rsrhfac5n.css';
import '../../css/k/k7o93czvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4qnnrb5s"/><path class="byajpt_sl"/><path class="rsrhfac5n"/><path class="k7o93czvb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:camera-off-2" {...props}></Icon>

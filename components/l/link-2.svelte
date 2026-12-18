<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cy2g59b2y.css';
import '../../css/l/lkeio49yv.css';
import '../../css/h/h8w7s986h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cy2g59b2y"/><path class="lkeio49yv"/><path class="h8w7s986h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:link-2" {...props}></Icon>

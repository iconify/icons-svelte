<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qx1u7lcno.css';
import '../../css/s/sch-0lb-w.css';
import '../../css/z/zxx0megje.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qx1u7lcno"/><path class="sch-0lb-w"/><path class="zxx0megje"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-zoom-out-2-twotone" {...props}></Icon>

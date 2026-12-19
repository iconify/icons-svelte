<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/il4crybxl.css';
import '../../css/j/j4ct5m05n.css';
import '../../css/k/k0_u3wkgb.css';
import '../../css/z/zxx0megje.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="il4crybxl"/><path class="j4ct5m05n"/><path class="k0_u3wkgb"/><path class="zxx0megje"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-status-2-twotone" {...props}></Icon>

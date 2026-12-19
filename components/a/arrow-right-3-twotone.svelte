<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ey-iqibqg.css';
import '../../css/x/x4al5tbox.css';
import '../../css/r/rgldz1bkv.css';
import '../../css/f/fsjw6h9am.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ey-iqibqg"/><g class="x4al5tbox"><path class="rgldz1bkv"/><path class="fsjw6h9am"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-3-twotone" {...props}></Icon>

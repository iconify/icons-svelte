<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/kzl_yxbjj.css';
import '../../css/r/rhfmf6b3l.css';
import '../../css/t/twv3j4isz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="kzl_yxbjj"/><path class="rhfmf6b3l"/></g><path class="twv3j4isz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-mute-duotone" {...props}></Icon>

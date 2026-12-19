<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/z/z09_jkr6y.css';
import '../../css/x/xheme-bxj.css';
import '../../css/z/z4vspd0eb.css';
import '../../css/r/rnlcpxbqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="z09_jkr6y"/><path class="xheme-bxj"/></g><path class="z4vspd0eb"/><path class="rnlcpxbqe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-duotone" {...props}></Icon>

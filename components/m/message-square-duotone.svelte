<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/a/ani2b_pwv.css';
import '../../css/c/clf_vznqh.css';
import '../../css/d/d_acf4bro.css';
import '../../css/g/g7faa2bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="ani2b_pwv"/><path class="clf_vznqh"/></g><path class="d_acf4bro"/><path class="g7faa2bnd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-square-duotone" {...props}></Icon>

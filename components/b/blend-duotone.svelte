<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/e/e9il2vb2i.css';
import '../../css/j/jfe-3hb2b.css';
import '../../css/i/iv_68ccuv.css';
import '../../css/v/v9j9nzbxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="e9il2vb2i"/><path class="jfe-3hb2b"/></g><path class="iv_68ccuv"/><path class="v9j9nzbxb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:blend-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/t/tz8n_9bnl.css';
import '../../css/i/iyplvcb6r.css';
import '../../css/q/qtqh1prhc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="tz8n_9bnl"/><path class="iyplvcb6r"/></g><path class="qtqh1prhc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-up-duotone" {...props}></Icon>

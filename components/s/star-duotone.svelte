<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/e/euqfsv5qn.css';
import '../../css/s/s92eo4bhy.css';
import '../../css/n/nl9szp3-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="euqfsv5qn"/><path class="s92eo4bhy"/></g><path class="nl9szp3-r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-duotone" {...props}></Icon>

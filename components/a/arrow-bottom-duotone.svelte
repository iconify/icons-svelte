<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/x/xm6r3zk5p.css';
import '../../css/o/og3wthb5b.css';
import '../../css/l/ly9vlq55y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="xm6r3zk5p"/><path class="og3wthb5b"/></g><path class="ly9vlq55y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-bottom-duotone" {...props}></Icon>

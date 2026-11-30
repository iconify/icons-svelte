<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n1xnc4fyw.css';
import '../../css/l/l0qc2pb3c.css';
import '../../css/x/xdyt4kb2n.css';
import '../../css/g/gn82babsb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n1xnc4fyw"/><path class="l0qc2pb3c"/><path class="xdyt4kb2n"/><path class="gn82babsb"/><path class="n1xnc4fyw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:smile-duotone" {...props}></Icon>

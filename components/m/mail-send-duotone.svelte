<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/k-w85cbsq.css';
import '../../css/d/dgy0tccut.css';
import '../../css/q/qw8u71b2n.css';
import '../../css/s/sigei6ulc.css';
import '../../css/f/fsppn6b1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k-w85cbsq"/><path class="dgy0tccut"/><path class="qw8u71b2n"/><path class="sigei6ulc"/><path class="fsppn6b1e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mail-send-duotone" {...props}></Icon>

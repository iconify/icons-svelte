<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/b/b_vq_roon.css';
import '../../css/k/k0tjsnb3i.css';
import '../../css/p/ppk7hob6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="b_vq_roon"/><path class="k0tjsnb3i"/><path class="ppk7hob6h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:balcony-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/amfv9tbro.css';
import '../../css/s/sz7vdrb3d.css';
import '../../css/o/ooe58ebkx.css';
import '../../css/k/k_5hd5bcb.css';
import '../../css/k/k3v8ozbmm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="amfv9tbro"/><path class="sz7vdrb3d"/><path class="amfv9tbro"/><path class="ooe58ebkx"/><path class="k_5hd5bcb"/><path class="k3v8ozbmm"/><path class="sz7vdrb3d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:globe-ban-duotone" {...props}></Icon>

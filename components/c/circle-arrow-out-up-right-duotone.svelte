<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nnv2grm4r.css';
import '../../css/p/pb81u0kgl.css';
import '../../css/m/mftpfxuvs.css';
import '../../css/j/jm-26ebop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nnv2grm4r"/><path class="pb81u0kgl"/><path class="mftpfxuvs"/><path class="jm-26ebop"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:circle-arrow-out-up-right-duotone" {...props}></Icon>

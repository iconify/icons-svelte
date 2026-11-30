<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m_vnfsbta.css';
import '../../css/w/w5i79a2na.css';
import '../../css/m/mvm7r4bea.css';
import '../../css/b/be3e8z6fp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m_vnfsbta"/><path class="w5i79a2na"/><path class="m_vnfsbta"/><path class="mvm7r4bea"/><path class="be3e8z6fp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sim-card-duotone" {...props}></Icon>

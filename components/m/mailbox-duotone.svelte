<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/swq7ocrat.css';
import '../../css/e/e8g9krb0j.css';
import '../../css/z/z901_cbmf.css';
import '../../css/s/swe3-2bcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="swq7ocrat"/><path class="swq7ocrat"/><path class="e8g9krb0j"/><path class="z901_cbmf"/><path class="swe3-2bcw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mailbox-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b795vobfp.css';
import '../../css/r/rqr4eobpa.css';
import '../../css/v/vp4n_qhci.css';
import '../../css/k/k3u07kbhq.css';
import '../../css/i/ifym7ib0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="b795vobfp"/><rect class="rqr4eobpa"/><path class="vp4n_qhci"/><circle class="k3u07kbhq"/><circle class="ifym7ib0j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:data-center" {...props}></Icon>

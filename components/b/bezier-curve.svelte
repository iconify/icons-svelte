<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bpacdk-_r.css';
import '../../css/x/xhnlt_ojd.css';
import '../../css/j/js7ilx3jc.css';
import '../../css/d/dlcawnbnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bpacdk-_r"/><rect class="xhnlt_ojd"/><line x1="6" x2="10" y1="5.5" y2="5.5"/><line x1="14" x2="18" y1="5.5" y2="5.5"/><circle class="js7ilx3jc"/><circle class="dlcawnbnu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bezier-curve" {...props}></Icon>

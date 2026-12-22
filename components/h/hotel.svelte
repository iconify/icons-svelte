<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/p/ppj6xqmsd.css';
import '../../css/l/lsma3ibsn.css';
import '../../css/x/x_pf7acxz.css';
import '../../css/o/oc2_occow.css';
import '../../css/o/opweo0-9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ppj6xqmsd"/><path class="lsma3ibsn"/><path class="x_pf7acxz"/><path class="oc2_occow"/><path class="opweo0-9d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:hotel" {...props}></Icon>

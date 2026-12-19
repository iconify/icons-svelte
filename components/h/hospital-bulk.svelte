<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h5ya-fu3h.css';
import '../../css/h/h0kjl0b7s.css';
import '../../css/x/xgchl40vm.css';
import '../../css/t/tkbb1pbqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h5ya-fu3h"/><path class="h0kjl0b7s"/><path class="xgchl40vm"/><path class="tkbb1pbqv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hospital-bulk" {...props}></Icon>

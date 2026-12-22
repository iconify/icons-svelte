<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/y/ykvy2x0-u.css';
import '../../css/k/k8j6wtbpa.css';
import '../../css/j/jc_whlbih.css';
import '../../css/t/t2k8rbbae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ykvy2x0-u"/><path class="k8j6wtbpa"/><path class="jc_whlbih"/><path class="t2k8rbbae"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:file-diff" {...props}></Icon>

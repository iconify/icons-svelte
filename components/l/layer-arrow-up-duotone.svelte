<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tklbr1gge.css';
import '../../css/k/kw5m91bzw.css';
import '../../css/q/qza_qbsdo.css';
import '../../css/v/vi6y1lb4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tklbr1gge"/><path class="kw5m91bzw"/><path class="qza_qbsdo"/><path class="vi6y1lb4b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:layer-arrow-up-duotone" {...props}></Icon>

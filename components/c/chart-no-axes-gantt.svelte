<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/e/e2axebf_v.css';
import '../../css/v/v9u-s_bzi.css';
import '../../css/n/nmy9h4b3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="e2axebf_v"/><path class="v9u-s_bzi"/><path class="nmy9h4b3s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:chart-no-axes-gantt" {...props}></Icon>

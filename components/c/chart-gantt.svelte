<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/c/com_qxfmn.css';
import '../../css/t/tf3ezeuxn.css';
import '../../css/x/x_cjzebky.css';
import '../../css/h/html0lwho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="com_qxfmn"/><path class="tf3ezeuxn"/><path class="x_cjzebky"/><path class="html0lwho"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-gantt" {...props}></Icon>

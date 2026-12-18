<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/c/com_qxfmn.css';
import '../../css/h/h4pi03bmp.css';
import '../../css/w/wbxziabcm.css';
import '../../css/d/d40skx0ji.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="com_qxfmn"/><path class="h4pi03bmp"/><path class="wbxziabcm"/><path class="d40skx0ji"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-column-increasing" {...props}></Icon>

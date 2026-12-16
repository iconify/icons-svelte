<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ecprkacfe.css';
import '../../css/x/xz_lg8k6q.css';
import '../../css/n/nmbqfzb3f.css';
import '../../css/l/l-r2e4a3l.css';
import '../../css/t/tvhncfcro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ecprkacfe"/><path class="wm-k xz_lg8k6q"/><path class="nmbqfzb3f wm-a"/><path class="l-r2e4a3l wm-k"/><path class="tvhncfcro wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ant-sketch" {...props}></Icon>

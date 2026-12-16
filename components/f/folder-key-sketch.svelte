<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ek9zikb0i.css';
import '../../css/g/g0wiy9bin.css';
import '../../css/g/gu5o-9bln.css';
import '../../css/h/hbdkl23nn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ek9zikb0i"/><path class="g0wiy9bin wm-a"/><path class="gu5o-9bln wm-k"/><path class="hbdkl23nn wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-key-sketch" {...props}></Icon>

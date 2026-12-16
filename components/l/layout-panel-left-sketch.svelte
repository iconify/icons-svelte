<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/niy85mllf.css';
import '../../css/m/mfdl30bsi.css';
import '../../css/m/moze05_ux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="niy85mllf"/><path class="mfdl30bsi wm-k"/><path class="moze05_ux wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:layout-panel-left-sketch" {...props}></Icon>

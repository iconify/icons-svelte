<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/bajvtfbek.css';
import '../../css/x/xw2odabpp.css';
import '../../css/j/jt7ltybwo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="bajvtfbek wm-k"/><path class="wm-k xw2odabpp"/><path class="jt7ltybwo wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sliders-horizontal-sketch" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/bsi4flb2h.css';
import '../../css/k/kavxrccrd.css';
import '../../css/a/a8vhm6b5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="bsi4flb2h wm-a"/><path class="kavxrccrd wm-k"/><path class="a8vhm6b5y wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:violin-sketch" {...props}></Icon>

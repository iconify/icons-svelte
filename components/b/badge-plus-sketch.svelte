<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/ca4gcdcmf.css';
import '../../css/m/mmu5bgbia.css';
import '../../css/g/giq5yqn9i.css';
import '../../css/g/g27z-ccge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ca4gcdcmf"/><path class="mmu5bgbia wm-a"/><path class="giq5yqn9i wm-k"/><path class="g27z-ccge wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:badge-plus-sketch" {...props}></Icon>

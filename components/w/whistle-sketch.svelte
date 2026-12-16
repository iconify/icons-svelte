<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c_btpcqml.css';
import '../../css/t/tp9m2bbhk.css';
import '../../css/c/cpeig5bry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c_btpcqml"/><path class="tp9m2bbhk wm-k"/><path class="cpeig5bry wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:whistle-sketch" {...props}></Icon>

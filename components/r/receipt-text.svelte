<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zggie-bju.css';
import '../../css/b/bjlej272g.css';
import '../../css/x/xi08b8bsd.css';
import '../../css/s/sbu-whbya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zggie-bju"/><path class="bjlej272g"/><path class="xi08b8bsd"/><path class="sbu-whbya"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-text" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rgldz1bkv.css';
import '../../css/f/fsjw6h9am.css';
import '../../css/n/npexi2b6w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rgldz1bkv"/><path class="fsjw6h9am"/><path class="npexi2b6w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-3-broken" {...props}></Icon>

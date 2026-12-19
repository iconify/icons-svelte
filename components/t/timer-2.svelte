<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/togecyd6e.css';
import '../../css/e/evd_udn_h.css';
import '../../css/b/bz_gadczn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="togecyd6e"/><path class="evd_udn_h"/><path class="bz_gadczn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-2" {...props}></Icon>

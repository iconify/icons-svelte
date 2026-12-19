<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/p/p71e6yb5p.css';
import '../../css/v/vc5a6m3yn.css';
import '../../css/u/u8s2g6bxj.css';
import '../../css/i/idfl8xrux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="p71e6yb5p"/><path class="vc5a6m3yn"/><path class="u8s2g6bxj"/><path class="idfl8xrux"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:filter-edit-broken" {...props}></Icon>

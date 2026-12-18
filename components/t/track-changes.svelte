<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/km10ztgen.css';
import '../../css/k/kg23zcb7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="km10ztgen"/><path class="kg23zcb7x"/><line x1="9.25" x2="11.25" y1="12.75" y2="14.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:track-changes" {...props}></Icon>

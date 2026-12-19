<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d-49qyztz.css';
import '../../css/l/l6xcs-bkv.css';
import '../../css/r/r6tnkbbcr.css';
import '../../css/k/k62cl7b7d.css';
import '../../css/h/hqmzcgbpr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d-49qyztz"/><path class="l6xcs-bkv"/><path class="r6tnkbbcr"/><path class="k62cl7b7d"/><path class="hqmzcgbpr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cards-bulk" {...props}></Icon>

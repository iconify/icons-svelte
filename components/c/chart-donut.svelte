<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/p/pd9an3sgv.css';
import '../../css/b/b0dk7kbij.css';
import '../../css/d/d0m78ub6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pd9an3sgv"/><path class="b0dk7kbij"/><path class="d0m78ub6l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-donut" {...props}></Icon>

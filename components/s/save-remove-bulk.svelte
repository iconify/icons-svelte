<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mnj6fqbmh.css';
import '../../css/c/cmf_8kuen.css';
import '../../css/q/q6yonubkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mnj6fqbmh"/><path class="cmf_8kuen"/><path class="q6yonubkm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:save-remove-bulk" {...props}></Icon>

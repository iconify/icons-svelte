<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/n/n9bjy_eny.css';
import '../../css/u/ukzlveggt.css';
import '../../css/y/yu3p_4b6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="n9bjy_eny"/><path class="ukzlveggt"/><path class="yu3p_4b6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:audio-square-outline" {...props}></Icon>

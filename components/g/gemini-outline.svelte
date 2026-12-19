<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f_pd8mbjs.css';
import '../../css/q/qo_lx0fls.css';
import '../../css/k/ktzvi-b3w.css';
import '../../css/h/hmqb92yej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f_pd8mbjs"/><path class="qo_lx0fls"/><path class="ktzvi-b3w"/><path class="hmqb92yej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gemini-outline" {...props}></Icon>

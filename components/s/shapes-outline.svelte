<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gz7g5nbbs.css';
import '../../css/g/g00xk7bki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gz7g5nbbs"/><path class="g00xk7bki"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shapes-outline" {...props}></Icon>

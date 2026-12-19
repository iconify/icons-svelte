<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pg5ud-bcf.css';
import '../../css/m/mkrn8lbjm.css';
import '../../css/f/fnj_yg9fb.css';
import '../../css/m/mn373wb9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pg5ud-bcf"/><path class="mkrn8lbjm"/><path class="fnj_yg9fb"/><path class="mn373wb9e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-remove-bulk" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r48pxtbdx.css';
import '../../css/j/j58h9_egw.css';
import '../../css/f/fiv9-rbxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r48pxtbdx"/><line x1="3" x2="7.5" y1="15.25" y2="15.25"/><path class="j58h9_egw"/><circle class="fiv9-rbxa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:nail-clipper" {...props}></Icon>

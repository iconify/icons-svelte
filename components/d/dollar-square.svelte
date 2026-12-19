<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h6b5tghsg.css';
import '../../css/l/l7bia5acn.css';
import '../../css/p/pxyheqb6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h6b5tghsg"/><path class="l7bia5acn"/><path class="pxyheqb6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dollar-square" {...props}></Icon>

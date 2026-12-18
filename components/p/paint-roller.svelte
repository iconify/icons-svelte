<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jk1fcnbdj.css';
import '../../css/a/a10g3w2ja.css';
import '../../css/e/es_pxretz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jk1fcnbdj"/><path class="a10g3w2ja"/><path class="es_pxretz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:paint-roller" {...props}></Icon>

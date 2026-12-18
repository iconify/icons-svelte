<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v_p5t7bgj.css';
import '../../css/g/gnuwisbti.css';
import '../../css/e/es66z4b7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v_p5t7bgj"/><path class="gnuwisbti"/><path class="es66z4b7i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:music-note" {...props}></Icon>

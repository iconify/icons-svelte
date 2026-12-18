<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pr52f_b5y.css';
import '../../css/m/mq22y7b2y.css';
import '../../css/z/zhisadloh.css';
import '../../css/t/twp1s7nwg.css';
import '../../css/d/djzt41beo.css';
import '../../css/j/jl0hhqbwi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="pr52f_b5y"><path class="mq22y7b2y"/><path class="zhisadloh"/><path class="twp1s7nwg"/><path class="djzt41beo"/><path class="jl0hhqbwi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:message-square-new" {...props}></Icon>

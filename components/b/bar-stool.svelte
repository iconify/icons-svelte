<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c0s0g4bco.css';
import '../../css/j/jxlukvb3k.css';
import '../../css/c/c_bb2dbex.css';
import '../../css/u/u8-gi_b8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c0s0g4bco"/><path class="jxlukvb3k"/><path class="c_bb2dbex"/><path class="u8-gi_b8l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bar-stool" {...props}></Icon>

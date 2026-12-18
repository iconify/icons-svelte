<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u285m3b2u.css';
import '../../css/n/nec5kqbhb.css';
import '../../css/o/o06vi21ma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u285m3b2u"/><path class="nec5kqbhb"/><path class="o06vi21ma"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:rupee" {...props}></Icon>

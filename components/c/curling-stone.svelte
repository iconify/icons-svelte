<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s6fawxb2u.css';
import '../../css/v/v-o1ahbfy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s6fawxb2u"/><line x1="3" x2="21" y1="15.5" y2="15.5"/><path class="v-o1ahbfy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:curling-stone" {...props}></Icon>

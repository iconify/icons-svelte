<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qnqkidcxq.css';
import '../../css/c/c3te7g3_x.css';
import '../../css/l/l5tktsbof.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qnqkidcxq"/><path class="c3te7g3_x"/><rect class="l5tktsbof"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paint-roller" {...props}></Icon>

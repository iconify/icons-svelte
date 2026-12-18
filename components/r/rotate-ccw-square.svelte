<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h9id-wbrf.css';
import '../../css/z/zpsz7nfqj.css';
import '../../css/a/arvnrebnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="h9id-wbrf"/><path class="zpsz7nfqj"/><path class="arvnrebnk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rotate-ccw-square" {...props}></Icon>

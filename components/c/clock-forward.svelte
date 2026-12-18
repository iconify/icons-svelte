<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i7iwaxteo.css';
import '../../css/i/iaauwdbgr.css';
import '../../css/z/zyte5etaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="i7iwaxteo"/><path class="iaauwdbgr"/><path class="zyte5etaf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:clock-forward" {...props}></Icon>

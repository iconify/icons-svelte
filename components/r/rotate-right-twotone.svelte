<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5igz3bor.css';
import '../../css/z/zuc71qykr.css';
import '../../css/i/i6xm63b5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b5igz3bor"/><path class="zuc71qykr"/><path class="i6xm63b5j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:rotate-right-twotone" {...props}></Icon>

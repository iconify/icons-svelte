<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l3n6zudtz.css';
import '../../css/b/bpni2ysen.css';
import '../../css/j/j2afv0vtl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l3n6zudtz"/><path class="bpni2ysen"/><path class="j2afv0vtl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-like-twotone" {...props}></Icon>

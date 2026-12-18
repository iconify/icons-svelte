<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bvqiplq_b.css';
import '../../css/o/oiho6exsn.css';
import '../../css/d/dnkw7pb5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bvqiplq_b"/><path class="oiho6exsn"/><path class="dnkw7pb5a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:centrifuge" {...props}></Icon>

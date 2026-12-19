<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c12lieb5b.css';
import '../../css/z/z6nxt7brb.css';
import '../../css/v/v29mq_bzi.css';
import '../../css/u/uubu8jdxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c12lieb5b"/><path class="z6nxt7brb"/><path class="v29mq_bzi"/><path class="uubu8jdxw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a7hpe1byj.css';
import '../../css/f/ftae9kbgg.css';
import '../../css/t/tk4h36tad.css';
import '../../css/a/asw1qdexc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a7hpe1byj"/><path class="ftae9kbgg"/><path class="tk4h36tad"/><path class="asw1qdexc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:backward-15-seconds" {...props}></Icon>

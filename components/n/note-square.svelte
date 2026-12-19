<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pglv0okqw.css';
import '../../css/f/f5ugf2bpo.css';
import '../../css/h/hxlpexamk.css';
import '../../css/p/pjcc1nnez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pglv0okqw"/><path class="f5ugf2bpo"/><path class="hxlpexamk"/><path class="pjcc1nnez"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-square" {...props}></Icon>

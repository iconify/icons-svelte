<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vi2w-8bpg.css';
import '../../css/a/adm5quhcn.css';
import '../../css/l/ly0ydeb9k.css';
import '../../css/p/pzeibwcxk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vi2w-8bpg"/><path class="adm5quhcn"/><path class="ly0ydeb9k"/><path class="pzeibwcxk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box-2-broken" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s30ep7boz.css';
import '../../css/a/adm5quhcn.css';
import '../../css/s/s6utxy02y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s30ep7boz"/><path class="adm5quhcn"/><path class="s6utxy02y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box" {...props}></Icon>

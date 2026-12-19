<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/aby2gllyw.css';
import '../../css/z/zra9jxbys.css';
import '../../css/j/j13nujytb.css';
import '../../css/h/h1c0uccju.css';
import '../../css/x/xv8sk-5oc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="aby2gllyw"/><path class="zra9jxbys"/><path class="j13nujytb"/><path class="h1c0uccju"/><path class="xv8sk-5oc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:radar-security-outline" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p-qrwnbnd.css';
import '../../css/v/v-zs6ki2v.css';
import '../../css/j/jcbt3c1kb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p-qrwnbnd"/><path class="v-zs6ki2v"/><path class="jcbt3c1kb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:musicnote-outline" {...props}></Icon>

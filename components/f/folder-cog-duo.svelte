<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dur3o2b9a.css';
import '../../css/z/z2owcnb2l.css';
import '../../css/q/q8vdfbk1f.css';
import '../../css/r/rq0acdbhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dur3o2b9a"/><path class="wm-s z2owcnb2l"/><path class="q8vdfbk1f wm-s"/><path class="rq0acdbhu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-cog-duo" {...props}></Icon>

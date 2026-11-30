<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z4k5tqb3n.css';
import '../../css/t/tnkriacgk.css';
import '../../css/w/w805mabcn.css';
import '../../css/g/g2kvxkvux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z4k5tqb3n"/><path class="tnkriacgk"/><path class="w805mabcn"/><path class="g2kvxkvux"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:code-duotone" {...props}></Icon>

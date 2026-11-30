<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/c/cvwo9q_mn.css';
import '../../css/a/ae-e09b3w.css';
import '../../css/t/t80c6b0ls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="cvwo9q_mn"/><path class="ae-e09b3w"/><path class="t80c6b0ls"/><path class="irrffbcbq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:grid-3x2-duotone" {...props}></Icon>

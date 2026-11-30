<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pesb89b7i.css';
import '../../css/l/lpvgtmbts.css';
import '../../css/a/aig6su53a.css';
import '../../css/q/q9cb5eypx.css';
import '../../css/z/zt6emqb5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pesb89b7i"/><path class="lpvgtmbts"/><path class="aig6su53a"/><path class="q9cb5eypx"/><path class="zt6emqb5k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gavel" {...props}></Icon>

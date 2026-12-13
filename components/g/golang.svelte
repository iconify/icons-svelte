<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yxgzkvbfi.css';
import '../../css/e/eveftkbnj.css';
import '../../css/h/hlx9m6bdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yxgzkvbfi"/><path class="eveftkbnj"/><path class="hlx9m6bdg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:golang" {...props}></Icon>

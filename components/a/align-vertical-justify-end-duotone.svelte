<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yoy136bel.css';
import '../../css/z/zpmbsqb2n.css';
import '../../css/e/eisa2cb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yoy136bel"/><path class="zpmbsqb2n"/><path class="yoy136bel"/><path class="zpmbsqb2n"/><path class="eisa2cb9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:align-vertical-justify-end-duotone" {...props}></Icon>

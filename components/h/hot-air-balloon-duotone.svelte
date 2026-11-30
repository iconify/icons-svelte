<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jdk-m01te.css';
import '../../css/c/c-ef0jbrz.css';
import '../../css/f/fb2ngd4wa.css';
import '../../css/j/j58qcnbgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jdk-m01te"/><path class="c-ef0jbrz"/><path class="fb2ngd4wa"/><path class="j58qcnbgd"/><path class="c-ef0jbrz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hot-air-balloon-duotone" {...props}></Icon>

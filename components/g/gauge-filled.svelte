<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/y/yx7p96b0w.css';
import '../../css/l/liop8wb6y.css';
import '../../css/x/xlq4e9ggw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGGdUtwbKe" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="yx7p96b0w"/></mask><g mask="url(#SVGGdUtwbKe)"><path class="liop8wb6y"/></g><path class="xlq4e9ggw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gauge-filled" {...props}></Icon>

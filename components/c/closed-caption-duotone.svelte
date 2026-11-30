<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zict2q9lv.css';
import '../../css/l/lho04ezla.css';
import '../../css/j/je3usacka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zict2q9lv"/><path class="lho04ezla"/><path class="je3usacka"/><path class="zict2q9lv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:closed-caption-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e-toz1bsi.css';
import '../../css/o/okp7pp4nk.css';
import '../../css/v/v3pi8klin.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e-toz1bsi"/><path class="okp7pp4nk"/><path class="v3pi8klin"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:star-minus-duotone" {...props}></Icon>

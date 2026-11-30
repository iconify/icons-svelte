<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i4lt7z0ex.css';
import '../../css/e/e4wbpf5oi.css';
import '../../css/m/mja955j-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i4lt7z0ex"/><path class="e4wbpf5oi"/><path class="mja955j-z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:phone-missed" {...props}></Icon>

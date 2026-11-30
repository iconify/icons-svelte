<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kgj-2cc9w.css';
import '../../css/o/oio7uh0en.css';
import '../../css/k/koz7755_u.css';
import '../../css/l/lnqk7fb0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kgj-2cc9w"/><path class="oio7uh0en"/><path class="koz7755_u"/><path class="kgj-2cc9w"/><path class="lnqk7fb0y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:receipt-swiss-franc-duotone" {...props}></Icon>

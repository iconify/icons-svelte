<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/e/ej-tizilo.css';
import '../../css/u/u07rm6b4o.css';
import '../../css/d/d79oyzb2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ej-tizilo"/><path class="u07rm6b4o"/><circle class="d79oyzb2x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:person-walking-cane" {...props}></Icon>

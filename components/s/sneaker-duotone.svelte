<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/ln5w5-b_c.css';
import '../../css/c/ccri6bbyo.css';
import '../../css/z/z6pbyqbts.css';
import '../../css/n/nhf06fbqe.css';
import '../../css/p/pdkc8dtfu.css';
import '../../css/n/nivfh3fdg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ln5w5-b_c"/><path class="ccri6bbyo"/><path class="z6pbyqbts"/><path class="nhf06fbqe"/><path class="pdkc8dtfu"/><path class="nivfh3fdg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sneaker-duotone" {...props}></Icon>

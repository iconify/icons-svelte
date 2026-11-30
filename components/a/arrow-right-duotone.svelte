<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qw6e6ib0y.css';
import '../../css/m/mo0zoenwe.css';
import '../../css/u/u6ihbtsvt.css';
import '../../css/b/bh4ej1bsv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qw6e6ib0y"/><path class="mo0zoenwe"/><path class="u6ihbtsvt"/><path class="bh4ej1bsv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-right-duotone" {...props}></Icon>

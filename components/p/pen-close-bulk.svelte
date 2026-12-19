<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ijh4i6bzd.css';
import '../../css/m/m4h8lnofo.css';
import '../../css/h/hjvrocclz.css';
import '../../css/g/g0fk7obns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ijh4i6bzd"/><path class="m4h8lnofo"/><path class="hjvrocclz"/><path class="g0fk7obns"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pen-close-bulk" {...props}></Icon>

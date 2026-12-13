<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/erxlvub2b.css';
import '../../css/w/wbtw5huqz.css';
import '../../css/g/gcu9jprdw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="erxlvub2b"/><path class="wbtw5huqz"/><path class="gcu9jprdw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:php" {...props}></Icon>

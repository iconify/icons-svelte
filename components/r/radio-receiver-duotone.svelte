<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t8g7a7-ce.css';
import '../../css/v/v5ffh9nan.css';
import '../../css/r/rj-2y8_ym.css';
import '../../css/y/y6e3kecwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t8g7a7-ce"/><path class="v5ffh9nan"/><path class="rj-2y8_ym"/><path class="t8g7a7-ce"/><path class="y6e3kecwn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:radio-receiver-duotone" {...props}></Icon>

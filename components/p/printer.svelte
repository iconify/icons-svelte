<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/c/cjt4judfd.css';
import '../../css/d/dr5t4kbpi.css';
import '../../css/e/es8-dcbnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="cjt4judfd"/><path class="dr5t4kbpi"/><path class="es8-dcbnt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:printer" {...props}></Icon>

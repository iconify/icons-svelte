<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j8_7_znbm.css';
import '../../css/x/xphip0boa.css';
import '../../css/n/n2ewvn4ih.css';
import '../../css/f/ffs26fbkv.css';
import '../../css/g/gl3o38_gx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j8_7_znbm"/><path class="xphip0boa"/><path class="n2ewvn4ih"/><path class="j8_7_znbm"/><path class="ffs26fbkv"/><path class="gl3o38_gx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:monitor-pause-duotone" {...props}></Icon>

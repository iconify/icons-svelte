<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jj-499b3r.css';
import '../../css/j/jr664ob2o.css';
import '../../css/r/rh208ecbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jj-499b3r"/><circle class="jr664ob2o"/><circle class="rh208ecbd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:truck-return" {...props}></Icon>

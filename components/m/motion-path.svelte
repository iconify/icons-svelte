<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w65t7vpsn.css';
import '../../css/d/d8_v1ebkw.css';
import '../../css/j/jsup6pb0r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="w65t7vpsn"/><path class="d8_v1ebkw"/><circle class="jsup6pb0r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:motion-path" {...props}></Icon>

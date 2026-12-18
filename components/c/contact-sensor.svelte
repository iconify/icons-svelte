<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j0bm_sb5j.css';
import '../../css/s/s8z1fgbjp.css';
import '../../css/l/l4tzb76qf.css';
import '../../css/j/jbbikeq3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j0bm_sb5j"/><rect class="s8z1fgbjp"/><circle class="l4tzb76qf"/><path class="jbbikeq3h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:contact-sensor" {...props}></Icon>

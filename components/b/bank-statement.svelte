<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y39lupb1i.css';
import '../../css/b/bme3sy75x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="y39lupb1i"/><path class="bme3sy75x"/><line x1="8" x2="12" y1="13.5" y2="13.5"/><line x1="14.5" x2="16" y1="13.5" y2="13.5"/><line x1="8" x2="12" y1="17" y2="17"/><line x1="14.5" x2="16" y1="17" y2="17"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bank-statement" {...props}></Icon>

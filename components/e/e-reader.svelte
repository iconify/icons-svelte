<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y39lupb1i.css';
import '../../css/x/x5y-ztd0i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="y39lupb1i"/><line x1="8" x2="16" y1="7" y2="7"/><line x1="8" x2="16" y1="10.5" y2="10.5"/><line x1="8" x2="13" y1="14" y2="14"/><circle class="x5y-ztd0i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:e-reader" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/skt8xiv2c.css';
import '../../css/f/fzzlxibta.css';
import '../../css/d/dod07ac1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="skt8xiv2c"/><line x1="7.5" x2="7.5" y1="3" y2="21"/><path class="fzzlxibta"/><circle class="dod07ac1v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:catalog" {...props}></Icon>

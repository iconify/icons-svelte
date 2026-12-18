<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/skt8xiv2c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="skt8xiv2c"/><line x1="4.5" x2="19.5" y1="12" y2="12"/><line x1="10.5" x2="13.5" y1="7.5" y2="7.5"/><line x1="10.5" x2="13.5" y1="16.5" y2="16.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:file-cabinet" {...props}></Icon>
